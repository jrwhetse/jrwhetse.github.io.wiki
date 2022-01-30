# Overview

Who is the PowerShell Developer Now!

# References

Website: <https://docs.microsoft.com/en-us/powershell/>

Editor: <https://code.visualstudio.com/>

## Learned Material

### Set Alias

I keep typing ll and command now found. Run the following to create an a ll alias with a function

    function ll {
       param(
         [Switch] $lrt
       )
       if ( $lrt ) {
         Get-ChildItem | Sort-Object LastWriteTime
       }
       else {
         Get-ChildItem $args
       }
    }

