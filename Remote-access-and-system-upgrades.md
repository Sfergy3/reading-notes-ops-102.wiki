# Remote access and system upgrades

https://techthoughts.info/ps1-should-you-learn-powershell/
https://www.theregister.com/2019/02/26/malware_ibm_powershell/
https://docs.microsoft.com/en-us/powershell/scripting/overview?view=powershell-7
https://docs.microsoft.com/en-us/powershell/scripting/learn/ps101/01-getting-started?view=powershell-7
https://ss64.com/ps/syntax-variables.html

## Notes
Powershell is another command line interface made by microsoft, It is usualy used by users that have higher access.
used by developers and leveraged by administrators, engineers and architects.
powershell can automate, reduce mistakes, is versatile, has a strong community and is being widely adopted

powershell attacks skip file systems and inject code into memory
cyber intrusions are now not only on storage devices

powershell is somewhat of a hybrid between microsoft linux and mac.
powershell is built on .net common langauage
Desired State Configuration (DSC) is a management framework that powershell uses. it allows you to use code to manage enterprise infrastructure.

powershell is pre-installed on most systmems
can be run normally or as an admin just like command prompt
companies might and should have restrictions on who can access the powershell.

variables in powershell are practically the same as linux
assign the variable with the sign "=" then call on the variable with the sign "$"
adding works similar to, you can assign a new variable (powr=1) then call on that variable ($powr) but to add numbers you make a new variable (supr=$powr) gie the value of the variable youre adding to in parentheses and then add the number outside of it. ($supr=($powr=1)+2) when you call upon the fucntion 3 will be displayed.

## things I want to know more about
since powershell was givn so much power how possible is it to really take some of that power away to prevent malicious attacks?