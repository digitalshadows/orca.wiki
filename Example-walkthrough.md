# Example walkthrough

The Orca has plenty of contextual help, so please refer to it with the -h or --help option if you get stuck. If you have enabled tab completion, then that's also a bit of a life saver!

Orca is centered around a "project" which is the collection of all the information you want to collect about a specific target. The project is given a title which is used with (almost) all Orca commands to reference the information you've collected.

Let's get started!

In order to perform an effective recon task, we need some initial information about the target. The Orca calls this "asset data". In order to get going we need to add some asset data.

We can either:
1. Add asset data from the command line, e.g., ```orca-recon add from_cli tesla -d tesla.com```
2. Add asset data from a file, e.g., ```orca-recon add import_asset_file tesla -f tesla.txt -t domain```
3. Add asset data from Domain Tools, specifically a CSV export from a reverse WHOIS search, e.g., ```orca-recon add import_domaintools -i tesla.csv tesla```

We can add assets of different types: 
* domains, e.g., tesla.com
* IP addresses, e.g., 8.8.8.8
* hostnames, e.g., ftp.tesla.com
* CIDR prefixes, e.g., 205.234.27.192/26
