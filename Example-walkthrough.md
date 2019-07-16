The Orca has plenty of contextual help, so please refer to it with the -h or --help option if you get stuck. If you have enabled tab completion, then that's also a bit of a life saver!

Orca is centered around a "project" which is the collection of all the information you want to collect about a specific target. The project is given a title which is used with (almost) all Orca commands to reference the information you've collected.

Let's get started!

# Add

In order to perform an effective recon task, we need some initial information about the target. The Orca calls this "asset data". In order to get going we need to add some asset data.

We can either:
1. Add asset data from the command line, e.g., ```orca-recon add from_cli tesla -d tesla.com```
2. Add asset data from a file, e.g., ```orca-recon add import_asset_file tesla -f tesla.txt -t domain```
3. Add asset data from Domain Tools, specifically a CSV export from a reverse WHOIS search, e.g., ```orca-recon add import_domaintools -i tesla.csv tesla```

We can add assets of different types: 
* domains, e.g., ```tesla.com```
* IP addresses, e.g., ```8.8.8.8```
* hostnames, e.g., ```ftp.tesla.com```
* CIDR prefixes, e.g., ```205.234.27.192/26```

# Discover

In the case where you have only a target's name, but no domains, you can use the two Discover modules to attempt to find domains related to a target:

1. Discover domains related to a target via a Google search, e.g., ```orca-recon discover domains_google tesla -o tesla``` 
2. Discover domains related to a target via a SHODAN search, e.g., ```orca-recon discover domains_shodan tesla -o tesla```

for each domain that is discovered by this method, the tool will prompt you if you wish to save the domain to the asset data in the database, for example:

```
[?] Starting Google scraping for domains for tesla
[!] Found 12 from Google

Discovered domain: tesla.com
Accept domain? [y/N]:
```
At any time you can view which assets are loaded into the database:

```
+----------+-----------+--------+--------+----------------------+----------+----------------------------+
| Asset ID | Value     | Type   | Origin | Infrastructure Check | Verified | Insert Time                |
+----------+-----------+--------+--------+----------------------+----------+----------------------------+
| 1        | tesla.com | domain | cli    | False                | False    | 2019-07-16 15:57:22.147912 |
+----------+-----------+--------+--------+----------------------+----------+----------------------------+
```

# Enum
Once asset data has been loaded into the database, additional information about those assets can be discovered.