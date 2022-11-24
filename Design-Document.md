# DESIGN DOCUMENT
## MINI PROJECT 2 Team
* Ian Gauk
* Yuxi Chen
* Luke Wismer

## General Overview

The application is split into two main sections, the first is a program that allows us to load data from a JSON file into a mongo database and creates indexes to simplify querying. The second part is a user interface to interact with the loaded JSON file.

The application is split into sections for each query. We send the DB collection to each of these query files to interact with the database and provide functionality such as searching for articles or listing venues.

## Detailed design

### load_json.py

Uses `mongo-import` to import data from a JSON file into our database, and then with `pyMongo` we create indexes that will help us speed up our following queries.

### MenuHelper
This file contains methods that are meant to help us create menus for our application; this includes obtaining input from our users and error handling. It is imported by every single screen class to create standardized menus throughout the application.

#### Methods
```
# Creates a selectable menu from a dictionary of possible options and method references
create_menu(dict)
```

### UI
This file contains classes and functions meant to help us display the results of our queries in a readable fashion to the user. Generally, methods in this class will receive a cursor that is already pointing to an executed query and then output the prettier row results to the standard output.

#### Methods
```
# Receives a cursor and outputs the rows from any cursor output in a pretty way
print_all(cursor)
```

#### Classes
```
# Simple query cache that takes a cursor and provides helper methods for selecting entries and printing out results
class QueryCache
```

## Testing Strategy
We performed general smoke testing on our application throughout the process to ensure that bugs were caught as soon as possible. Some bugs that we found while coding and fixed were:

- Not clearing the query cache for our results when creating a new query, resulting in documents piling up into our cache and duplicate entries
- Searches were not matching whole words
- Search results were taking too long on large datasets

## Group Work Strategy
### Method of coordination
We used discord primarily to communicate what group members were doing and what was left to be done (plus GitHub issues for issues found along the way) as well as our documentation page.

### Ian

Approximate time spent: 10h
- Added UI menu helper methods
- Added helper methods for printing cursor contents
- Added search for articles section
- Helped finalize the search for authors
- Worked to find a solution for counting the number of referenced articles

### Luke

### Yuxi

