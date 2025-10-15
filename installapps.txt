# Save this script as InstallApps.ps1

# List of applications to install
$apps = @(
    "Google.Chrome.EXE",       # Google Chrome
    "VideoLAN.VLC",                # VLC Media Player
    "notepadplusplus",    # Notepad++
    "7zip.7zip",          # 7-Zip
    "python",             # Python
    "git.git",             # Git
"Microsoft.PowerShell",
"Microsoft.VCRedist.2005.x86",
"Microsoft.VCRedist.2008.x86",
"Microsoft.VCRedist.2008.x64",
"Microsoft.VCRedist.2010.x86",
"Microsoft.VCRedist.2010.x64",
"Microsoft.VCRedist.2012.x86",
"Microsoft.VCRedist.2012.x64",
"Microsoft.VCRedist.2013.x86",
"Microsoft.VCRedist.2013.x64",
"Microsoft.VCRedist.2015+.x86",
"Microsoft.VCRedist.2015+.x64",
"Microsoft.DotNet.DesktopRuntime.8",
"Microsoft.DotNet.DesktopRuntime.9",
"Microsoft.DotNet.AspNetCore.8",
"Microsoft.WinDbg",
"Perplexity.Comet"
)

# Loop through each app and install it
foreach ($app in $apps) {
    Write-Host "Installing $app..." -ForegroundColor Green
    winget install --id $app --silent --accept-source-agreements --accept-package-agreements
}
