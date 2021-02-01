# Fix Discord Crash

**Method - 1:**   
<pre><code>mv /Applications/Discord.app/Contents/MacOS/Discord /Applications/Discord.app/Contents/MacOS/Discord_exec   
sysctl -n machdep.cpu.brand_string | grep FX > /dev/null 2>&1  
x=$(echo $(( $? != 0 ? 5 : 4 )))   
echo "MKL_DEBUG_CPU_TYPE=$x \$(dirname \"\$0\")/Discord_exec" >/Applications/Discord.app/Contents/MacOS/Discord   
chmod +x /Applications/Discord.app/Contents/MacOS/Discord</code></pre>

**Revert Method - 1:**   
<pre><code>rm -rf /Applications/Discord.app/Contents/MacOS/Discord
mv /Applications/Discord.app/Contents/MacOS/Discord_exec /Applications/Discord.app/Contents/MacOS/Discord</code></pre>  

**Method - 2:**   
```
mv [ ! -d $HOME/Library/LaunchAgents ] && mkdir $HOME/Library/LaunchAgents   
AGENT=$HOME/Library/LaunchAgents/environment.plist   
sysctl -n machdep.cpu.brand_string | grep FX >/dev/null 2>&1   
x=$(echo $(($? != 0 ? 5 : 4)))   
cat >$AGENT <<EOF   
<?xml version="1.0" encoding="UTF-8"?>   
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">   
<plist version="1.0">   
<dict>   
 <key>Label</key>   
 <string>mkl-debug</string>   
 <key>ProgramArguments</key>   
 <array>   
 <string>sh</string>   
 <string>-c</string>   
    <string>launchctl setenv MKL_DEBUG_CPU_TYPE $x;</string>   
 </array>   
 <key>RunAtLoad</key>   
 <true/>   
</dict>   
</plist>   
EOF   
launchctl load ${AGENT} >/dev/null 2>&1      
launchctl start ${AGENT} >/dev/null 2>&1
```     
 
**Revert Method - 2:**   
<pre><code>AGENT=~/Library/LaunchAgents/environment.plist   
launchctl stop ${AGENT} > /dev/null 2>&1   
launchctl unload ${AGENT} > /dev/null 2>&1   
rm -rf $AGENT</code></pre>     

**NOTE:** METHOD-2 Requires reboot to take effect.   
**CREDITS:** XLNC at AMD-OSX [discord server](https://discord.com/invite/EfCYAJW)