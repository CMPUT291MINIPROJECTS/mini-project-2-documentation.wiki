# DESIGN DOCUMENT
## MINI PROJECT 2 Team
* Ian Gauk
* Yuxi Chen
* Luke Wismer

**Warning: There is a bug in the list venue function for the 1m dataset, please do not run it on the 1m dataset.**

## General Overview

The application is split into two main sections, the first is a program that allows us to load data from a JSON file into a mongo database and creates indexes to simplify querying. The second part is a user interface to interact with the loaded JSON file.

The application is split into sections for each query. We send the DB collection to each of these query files to interact with the database and provide functionality such as searching for articles or listing venues.

## Detailed design

### load_json.py

Uses `mongo-import` to import data from a JSON file into our database, and then with `pyMongo` we create indexes that will help us speed up our following queries. Also, create the index for multiple fields to help search.

### list venues

The user should be able to enter a number n and see a listing of the top n venues. For each venue, list the venue, the number of articles in that venue, and the number of articles that reference a paper in that venue. It will print the result based on the number of papers that reference the venue with the top most cited venues shown first. 

### Add an article

The user should be able to add an article to the collection by providing a unique id, a title, a list of authors, and a year.

### Search an Author

The user will be able to search for an author based on a user-inputted keyword. They will be returned results of all authors' names their keyword matches and each author's respective number of publications. Then the user will be able to select an author to view more information such as name, year, and venue of every publication by that author (the results are sorted in descending order based on the year published).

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

Approximate time spent: 8h
- Built version 1 of author keyword searching
- Created a custom author cache class for version 1
- Helped finalize the search for authors
- Performed testing across different tasks to ensure functionality

### Yuxi

Approximate time spent: 12h
- Added list venues
- Added the load JSON
- Added search for articles section and fixed the bug
- Helped finalize the search for authors
- Debug the code and test

