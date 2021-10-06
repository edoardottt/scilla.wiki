- **Help command**:

    - `scilla help`

- **Examples**:

    - `scilla examples`

- **DNS enumeration**:
    
    - `scilla dns -target target.domain`
    - `scilla dns -o txt -target target.domain`
    - `scilla dns -o html -target target.domain`
    - `scilla dns -plain -target target.domain`

- **Subdomains enumeration**:

    - `scilla subdomain -target target.domain`
    - `scilla subdomain -w wordlist.txt -target target.domain`
    - `scilla subdomain -o txt -target target.domain`
    - `scilla subdomain -o html -target target.domain`
    - `scilla subdomain -i 400 -target target.domain`
    - `scilla subdomain -i 4** -target target.domain`
    - `scilla subdomain -c -target target.domain`
    - `scilla subdomain -db -target target.domain`
    - `scilla subdomain -plain -target target.domain`
    - `scilla subdomain -db -no-check -target target.domain`
    - `scilla subdomain -db -spyse -target target.domain`
    - `scilla subdomain -db -vt -target target.domain`

- **Directories enumeration**:

    - `scilla dir -target target.domain`
    - `scilla dir -w wordlist.txt -target target.domain`
    - `scilla dir -o txt -target target.domain`
    - `scilla dir -o html -target target.domain`
    - `scilla dir -i 500,401 -target target.domain`
    - `scilla dir -i 5**,401 -target target.domain`
    - `scilla dir -c -target target.domain`
    - `scilla dir -plain -target target.domain`
    - `scilla dir -nr -target target.domain`

- **Ports enumeration**:
      
    - Default (all ports, so 1-65635) `scilla port -target target.domain`
    - Specifying ports range `scilla port -p 20-90 -target target.domain`
    - Specifying starting port (until the last one) `scilla port -p 20- -target target.domain`
    - Specifying ending port (from the first one) `scilla port -p -90 -target target.domain`
    - Specifying single port `scilla port -p 80 -target target.domain`
    - Specifying output format (txt)`scilla port -o txt -target target.domain`
    - Specifying output format (html)`scilla port -o html -target target.domain`
    - Specifying multiple ports `scilla port -p 21,25,80 -target target.domain`
    - Specifying common ports `scilla port -common -target target.domain`
    - Print only results `scilla port -plain -target target.domain`

- **Full report**:
      
    - Default (all ports, so 1-65635) `scilla report -target target.domain`
    - Specifying ports range `scilla report -p 20-90 -target target.domain`
    - Specifying starting port (until the last one) `scilla report -p 20- -target target.domain`
    - Specifying ending port (from the first one) `scilla report -p -90 -target target.domain`
    - Specifying single port `scilla report -p 80 -target target.domain`
    - Specifying output format (txt)`scilla report -o txt -target target.domain`
    - Specifying output format (html)`scilla report -o html -target target.domain`
    - Specifying directories wordlist `scilla report -wd dirs.txt -target target.domain`
    - Specifying subdomains wordlist `scilla report -ws subdomains.txt -target target.domain`
    - Specifying status codes to be ignored in directories scanning `scilla report -id 500,501,502 -target target.domain`
    - Specifying status codes to be ignored in subdomains scanning `scilla report -is 500,501,502 -target target.domain`
    - Specifying status codes classes to be ignored in directories scanning `scilla report -id 5**,4** -target target.domain`
    - Specifying status codes classes to be ignored in subdomains scanning `scilla report -is 5**,4** -target target.domain`
    - Use also a web crawler for directories enumeration `scilla report -cd -target target.domain`
    - Use also a web crawler for subdomains enumeration `scilla report -cs -target target.domain`
    - Use also a public database for subdomains enumeration `scilla report -db -target target.domain`
    - Specifying multiple ports `scilla report -p 21,25,80 -target target.domain`
    - Specifying common ports `scilla report -common -target target.domain`
    - No follow redirects `scilla report -nr -target target.domain`
    - Use Spyse as subdomains source `scilla report -db -spyse -target target.domain`
    - Use VirusTotal as subdomains source `scilla report -db -vt -target target.domain`