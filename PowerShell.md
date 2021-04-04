For Windows, I suggest to
- set the terminal color scheme ([[alacritty]] example provided), and
- make sure the terminal of choice is launching the desired powershell executble 
    (for alacritty, set the option in `alacritty.yml`, e.g.
    ```
    shell:
        program: pwsh
    ```
    for PowerShell 7), and
- set the following color options in your powershell profile ([read this](https://thetechhacker.com/2020/03/20/create-a-powershell-profile-on-windows-10/) for more info):
    ```
   Set-PSReadlineOption -Colors @{
       "Command"="`e[35m";
       "Comment"="`e[93m";
       "ContinuationPrompt"="`e[30m";
       "Default"="`e[30m";
       "Emphasis"="`e[36m";
       "Error"="`e[91m";
       "Keyword"="`e[31m";
       "Member"="`e[35m";
       "Number"="`e[90m";
       "Operator"="`e[31m";
       "Parameter"="`e[95m";
       "InlinePrediction"="`e[94m";
       "Selection"="`e[30;47m";
       "String"="`e[34m";
       "Type"="`e[35m";
       "Variable"="`e[95m";
   }
    ```