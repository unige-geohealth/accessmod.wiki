AccessMod 5 Scaling up
====================== 

Multicriteria best location algorithm.
111This draft will define the new approach for locate new facilities, with de description of user input.


Definition:

* Candidate: a non-null raster cell that could be used to evaluate a new facility location.

Syntax :

* '.' Not an option
* '?' Option
* '[]' Interaction mode (table, select, checkbox, radio, numeric, text)
* '||' Concept alternative. E.g developpers will have to choose.
* '()' not shown

INPUT
-----


### BASE INPUT 

* [select] Population + population residual.
* [select] Merged land cover.

### OPTIONAL

* [select] scenario table ?
* [select] capacity table ?
* [select] facilities ?

### UI INPUT

* [table] Table capacity.
* [table] Table model.
* [table] Facilities selection ?


CANDIDATE SELECTION
-------------------

### A. Initial candidates based on :

* A1. NOT NULL ( Population or Population residual) || (land cover merged) 
* A2. [checkbox] Use vector exclusion zone ? [select] vector ? [radio] inside/outside ? [numeric] Buffer distance?
* A3. [checkbox] Use land cover category to exclude ? [multiple select] Categories ?

### B. Rules to re-evaluate after each new located facility :

* B1. [checkbox] Exclude candidates within distance from other facilities (incl. new one) ? distance [numeric]
* B2. [checkbox] Exclude candidates if there is no population ?


### C. Multi criteria model (priority index from 0 to 100)

* C1. [checkbox] Sum of population inside radius? [numeric] Distance km ?
* C2. [checkbox] Travel time to other facilities? [numeric] Min Time (minutes) ? [numeric] Max Time (minutes)
* C3. [checkbox] Custom uploaded raster suitability map ? [select] Raster ?





