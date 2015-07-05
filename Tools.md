The source directory contains data manipulation tools:

* abn.py - parses the Australian Business Register (ABR) (http://data.gov.au/dataset/abn-bulk-extract) data to produce a file for State == SA (a subset of the result is uploaded as sa_subset.txt) abn.py turns out to almost be a generic XML to CSV tool that may have a use with other 'simple' XML sources.

* get_businesses.py - extracts the postcode, abn, start and end dates from the data produced by abn.py. This tool uses the Business-Names-register (http://data.gov.au/dataset/asic-companies-register) to augment this data with company registration date where it is available and not known within the ABR data

* subset.cpp - pick a random subset of a csv file, including the first (header) row

* each_yr.sh - run a script on a datafile for each year from 2001 to 2014
  example usage:
  ./each_yr.sh ../data/businesses.sa.csv ./openings.sh | egrep ^5042


* openings.sh - list the number of openings by postcode for a given year

* closings.sh - list the number of closings by postcode for a given year

* total_businesses.sh - list the number of businesses in a postcode area on a given year
