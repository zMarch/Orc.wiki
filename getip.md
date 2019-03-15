## getip
getip uses two methods to retrieve the external IP address of the box. It tries using "whatismyip.akamai.com" over HTTPS using either curl or wget, and also tries query one of Googles nameservers with Dig that returns your external IP.

Google and Akamai were chosen as they are less suspect than, say, ifconfig.co or whatever in any upstream logs.

## Command Source Code
```
getip() {
#we use akamai and google here because they're gonna look less dodgy in SOC's lolgs
echo "Attempting to get IP..."
echo -ne "HTTP says: "
	if hash curl>/dev/null; then
	curl -k https://whatismyip.akamai.com
	echo -ne "\n(used curl)"
	else
	wget -qO- --no-check-certificate https://whatismyip.akamai.com
	echo -ne "\n(used wget)"
	fi
echo ""
echo -ne "DNS says: "
	if hash dig>/dev/null; then
	dig TXT +short o-o.myaddr.l.google.com @ns1.google.com | tr -d \"
	echo -ne "(used dig)\n"
	else
	host -t txt o-o.myaddr.l.google.com ns1.google.com | grep descriptive | awk -F ' ' '{print $4}' | tr -d '"' | tr -d "\n"
	echo -ne "(used host)\n"
	fi
}
```