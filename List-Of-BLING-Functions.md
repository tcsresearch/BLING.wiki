<h3> Functions That Are Testable </h3> 
<h4> Kernel Related Functions </h4>
<ul>
<li> KConfigTool - Utility for getting and saving Linux kernel config </li>
<li> KMirrorTool - Creates a mirror of Fedora Kernel repos </li>
</ul>

<h4> Display Functions </h4>
<ul>
<li> DisplayLine - Outputs a separator line </li>
<li> ColorBox - Enhanced replacement of EchoBox </li>
<li> EchoBox  - To be replaced with ColorBox </li>
<li> NewEchoBox - Possible successor to EchoBox </li>
<li> SimpleBanner - Displays a simple banner </li>
<li> Cecho - Colorized echo enhancement </li>
<li> CenterEcho - Centered echo enhancement </li>
<li> ColorBanner - Displays a colored banner </li>
<li> SimpleBanner - Displays a simple banner </li>
<li> Today - Shows today's date is a customizable format </li>
<li> Pause - Adds a pause before proceeding (inspired by pause command in DOS) </li>
<li> Usage - Shows how to use a function </li>
<li> duls - du + ls combined </li>
<li> gits - Add custom gitls command for colorized file listing </li>
</ul>

<h4> Misc Functions </h4>
<ul>
<li> CheckRoot - Checks if current user has root privileges </li>
<li> CommandExists - Checks if a command exists </li>
<li> FLIPTool - Find Largest Installed Packages (FLIP) Tool </li>
<li> ListRepos - List Repos </li>
<li> die - exit a script gracefully </li>
</ul>

<hr>
<h3> Functions Under Development (For Developers) </h3>
<ul>
<li> AdvancedLoader - Checks to confirm a function is present before sourcing it into BLING. </li>
<li> IfFileExists - Determines if a file exists or not. </li>
<li> IfFolderExists - Determines if a folder exists or not. </li>
<li> SourceExcludesFile - Sources an excludes file and saves contents to an excludes variable. </li>
<li> FuncUtil - Utility with helpful function utilities. </li>
<li> ExportHacks - Sets and unsets BASH export hacks </li>
<li> SanityChecker_Cecho - Checks if Cecho is installed and enables/disables echo alias </li>
</ul>

<h3> Functions Under Development (Utilities) </h3>
<ul>
<li> SystemFunctions - Displays various system info </li>
<li> mkcd - Make a directory & enter it </li>
<li> extract - Universal extractor </li>
<li> hgrep - search history </li>
<li> dirsize - shows size of a directory </li>
<li> path - Show path in readable format </li>
<li> Detect-Chipsets - Uses inxi to display chipsets. </li>
<li> SimonSed - A wrapper with many functions to simplify usage of sed. </li>
<li> SudoWrapper - Wrapper to run command under sudo if not root. </li>
<li> CronTool - Cron utility </li>
<li> Detect-Chipsets - Detects and displays installed chipsets. </li>
<li> DisableSecureBoot - Disables secure boot. </li>

</ul>

<hr>
<h3> Development Functions </h3>
<ul>
<li> BLINGDev_PreLoader - Assist with loading *.conf files under config/, and also *.bfunc files under functions/ </li>
<li> BLINGDev_CheckCmdLines - Various Misc functions for parsing CmdLine arguments such as $1, etc. </li> 
<li> BLINGDev_GenerateCase - Generate a BASH case statement that you can then integrate into another script or use directly </li>
<li> BLINGDev_Rummage - (RUnMainGEnerator) Generates a RunMain.sh script from files in a folder for use with BLINGDev-GenerateCase. </li>
<li> BLINGDev_SanityChecker - Checks if a file or folder exists and displays colorized status. </li>
</ul>
