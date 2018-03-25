# Writing a new _dbacheck_

If you ever wrote a unit test, especially using Pester, writing a new check for dbatools should feel familiar. It is an automated environmental check, which is implemented as a Pester unit test. Unit tests typically are organised in AAA fashion. Arrange, Act, Assess. It works well for environmental checks too with one difference: the _Act_ becomes _Collect_

Each check should be tested. It is not as crazy as it might sound. Unit testing unit tests might sound like going down a rabbit hole, but unit testing environmental checks is very important, and very different when you think about it. You can [read more](http://jakubjares.com/2017/12/07/testing-your-environment-tests/) about it or just agree and accept that is the reason why fully functional _check_ in _dbachecks_ is defined in 3 files. 

# Let's look at an example. 

## The checks file
`/checks/Database.Tests.ps1` is where the pester test implementing the check is defined. Think about it as a definition of `what` the check actually does, and `why`, but not how. 

```PowerShell
Describe "Database Collation" -Tags DatabaseCollation, FastDatabase, $filename {
    # Arrange
    $settings = Get-SettingsForDatabaseCollactionCheck

    # Collect (Act)
    @(Get-Instance).ForEach{
        Context "Testing database collations on $psitem" {
            @(Get-DatabaseInfo -SqlInstance $psitem).ForEach{

                # Assess
                It "Collation of [$($psitem.Database)] should be as expected" {
                    $psitem | Assert-DatabaseCollation -With $settings -Because 'you will get collation conflict errors in tempdb' 
                }
            }
        }
    }
}
```

### `Describe` defines our check. 
* It should have a short text describing what it is supposed to check (`Database Collation`) in our example
* The text should use *double quotes* (`"Database Collation"`) which helps with our parsing in `Get-DbcCheck` and unit tests
* It should have `-Tags` parameter
* It should have at least two tag values. First a unique tag acting as a the name and identifier of the check, and the last one `$filename` which allows to quickly select all tests from a specific file just by tag
* The tag values should be singular while `-Tags` parameter is plural

### `Arrange` is when we get the configuration for the check. To help with readability and testability follow this conventions
* use a single variable named `$settings` that will contain a hashtable with your settings
* initialise the `$settings` with function named `Get-SettingsFor<yourcheckname>Check`

### Act, `Collect` the data from all requested clusters, instances, databases, whatever
* `(Get-Instance)` internally uses either `-SqlInstance` parameter passed to `Invoke-DbcCheck` or preconfigured value. This makes the behaviour more consistent and the test definition easier to read, if somebody just wants to understand what the check actually tests. 
* `Context` provides additional information for the output. Make sure the text ends with instance or computer name. This helps with PowerBI reporting
* `(Get-DatabaseInfo)` collects all the necessary details to the lowest level on which the check is to be performed. 
* You may still see some old examples explicitly including or excluding databases, but if only possible avoid it. `Get-DatabaseInfo` respects the `-Database` parameter from `Invoke-DbcCheck` similarly to `Get-Instance` being smart enough to provide data for correct instnaces. 

### `Assess` the configuration or state
* `It` is the Pester's test. Provide description of what is expected, including the name or some identifier of the entity being tested. `It "Collation of [$($psitem.Database)] should be as expected"`
* Don't go overboard with variables in that string, trying to describe the expected values. In the output it is more important to see what was tested rather than what values were compared. If it output is green, nobody will read it. If it is red the expected and actual values will be available anyway. 
* Honestly, keep the text short and variables to the minimum. The goal here is to provide short and easy to digest information of what the check is doing. Consider the two examples. `It "database [($psitem.Database)]collation ($($psitem.DatabaseCollation)) should match server collation ($($psitem.ServerCollation)) for $($psitem.Database) on $($psitem.SqlInstance)" {` and `It "Collation of [$($psitem.Database)] should be as expected" {`. Which one is easier to read and understand what the test is testing? 
* Avoid any conditional statements. If you think there is a good reason to have them here, try moving them to the `Assert` function and you might discover it makes the check better (easier to read, and easier to test)
* pipe `$psitem` to an assert function `$psitem | Assert-DatabaseCollation`
* if the test needs configuration pass it to the assert function like so `-With $settings`
* Use `-Because`. Explain why the test is important

## The assertions file 
`/checks/Database.Asserts.ps1` is where the `how` of the check. You will find the implementation of the check there. 

```PowerShell
function Get-SettingsForDatabaseCollactionCheck {
    $Wrongcollation = Get-DbcConfigValue policy.database.wrongcollation
    return @{
        WrongCollation = $Wrongcollation
        ExcludedDatabase = @("ReportingServer", "ReportingServerTempDB")+@($Wrongcollation)
    }
}

function Assert-DatabaseCollation {
    param (
        [parameter(Mandatory=$true,ValueFromPipeline=$true)]
        [object[]]$TestObject,
        [parameter(Mandatory=$true)][Alias("With")]
        [object]$TestSettings,
        [string]$Because
    )
    process {
        if ($TestObject.Database -in $TestSettings.ExcludedDatabase) {
            # if it is one of the excluded databases than we expect the database collation not to match the server one
            $TestObject.DatabaseCollation | Should -Not -Be $TestObject.ServerCollation -Because $Because 
        } else { 
            # otherwise it should match
            $TestObject.DatabaseCollation | Should -Be $TestObject.ServerCollation -Because $Because 
        }
    }
}
```

### Configuration for the check is implemented using PSFramework. 
* If you need to define new configuration options have a look at `configurations.ps1` file. 
* Regardless if you need one value or many, always create a _getter_ function that returns a hash table. 
* By convention this method should be called `Get-SettingsFor<yourcheckname>Check` in our example `Get-SettingsForDatabaseCollationCheck`
* Don't be tempted to just do `Get-DbcConfigValue` inside the assert function, or in the check file. It will be very difficult test test the check if you do so. 

### Assert function implements all the necessary assertions in all the possible conditions. Whatever is in this function can and should be tested.
* Copy and paste param block. It should be the same for all assert functions and look like so
```PowerShell
    param (
        [parameter(Mandatory=$true,ValueFromPipeline=$true)]
        [object[]]$TestObject,
        [parameter(Mandatory=$true)][Alias("With")]
        [object]$TestSettings,
        [string]$Because
    )
```
* Use the `process` block
* Use the pester `Should` to test what needs testing

## Test the test file
`/tests/checks/Database.Asserts.Tests.ps1` is where we unit test our tests, or more specifically assertions used in checks.

```PowerShell
Describe "Testing the $commandname checks" -Tags CheckTests, "$($commandname)CheckTests" {
    Context "Validate the database collation check" {
        Mock Get-DbcConfigValue { return "mySpecialDbWithUniqueCollation" } -ParameterFilter { $Name -like "policy.database.wrongcollation" }
        
        $testSettings = Get-SettingsForDatabaseCollactionCheck

        It "The test should pass when the database is not on the exclusion list and the collations match" {
            @{
                Database = "db1"
                ServerCollation = "collation1"
                DatabaseCollation = "collation1"
            } |
            Assert-DatabaseCollation -With $testSettings
        }

        It "The test should fail when the database is not on the exclusion list and the collations do not match" {
            {
                @{
                    Database = "db1"
                    ServerCollation = "collation1"
                    DatabaseCollation = "collation2"
                } |
                Assert-DatabaseCollation -With $testSettings
            } | Should -Throw
        }
    }
```

* mock `Get-DbcConfigValue` and use the _getter_ to get the configuration for testing. 
* test for failures as well as passes. 

### A few general conventions
* use `$psitem` in stead of `$_`
* in general use full names instead of aliases 
* put the check components in the 3 files in the same alphabetical order (alphabetical when looking at the unique check name
* assertions should validate values not `True` or `False` if possible
```PowerShell
'The Result' | Should -Be 'The Result'
```
provides better information in case there is a problem than 
```PowerShell
('The Result' -eq 'The Result') | Should -BeTrue
```