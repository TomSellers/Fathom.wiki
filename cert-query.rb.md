
### Usage

***

````
Usage: cert-query.rb [options]

Query options:
    -p, --port <number>              Search for specified port number
    -k, --key-size <number>          Search for TLS certs with a specific key size.
        --key-max <number>           Search for TLS certs with the specified size or SMALLER
        --key-min <number>           Search for TLS certs with the specified size or LARGER
        --key-type <string>          Search for TLS certs with the specified key type (RSA/ECDSA/DSA)
        --thumbprint <string>        Search for TLS certs with the specified string in its SHA-1 thumbprint
        --cert-expired               Show only services where the TLS certificate has expired.
    -s, --service <string>           Search service, product, and information fields for the specified string
    -o, --operating-system <string>  Search for specified OS string
        --sig-algo <string>          Search for TLS certs signed with a certain signature algorithm
        --all-ports                  Return a list of all open ports in the logs

Filter options:
        --ip-filter <ip_address>     Filter results by IP Address
                                     Acceptable formats are as a single IP address   (xxx.xxx.xxx.xxx)
                                     or in IP/CIDR notation                          (xxx.xxx.xxx.xxx/xx)
                                     or in IP/netmask notation                       (xxx.xxx.xxx.xxx/xxx.xxx.xxx.xxx)
        --start-date <YYYY-MM-DD>    Limit output to hosts scanned ON or AFTER the specified date, valid delimiters are . / and -
        --end-date <YYYY-MM-DD>      Limit output to hosts scanned ON or BEFORE the specified date, valid delimiters are . / and -
    -e, --exclude-port <number>      Exclude results matching the specified port
    -x, --exclude-service <string>   Exclude service where the service name or product matches the specified string
        --exclude-os <string>        Exclude results matching the specified OS (if the OS is identified by Nmap)

Misc options:
    -l, --log <location>             *Specify a particular Nmap XML file or the location of the directory containing Nmap XML logs
    -r, --report <filename>          *Output results to specified file, as opposed to the terminal
    -b, --bare                       Output IP Address only
    -c, --csv                        Output results in CSV format
        --metrics [number]           Generate OS and port statistics, optionally limit result count

    -v, --version                    Show version information
    -h, --help                       Show this message
````

### Examples

***
Search for TLS wrapped ports on port 8443

    ./cert-query.rb -p 8443
				
Search for all http services, exclude those on port 443, output in CSV format

    ./cert-query.rb -s http -e 443 -c 
				
Show the top 10 issuers, bit strengths, signature algorithms, thumbprints, services, etc.

    ./cert-query.rb --metrics 10
				
