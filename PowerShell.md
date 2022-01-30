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

### Grep

    .\strings.exe 'C:\Windows\Temp\arbortext_layout_developer\PTCArbortextLD Win64 12.0.0.1.exe' | Select-String -Pattern "option"

