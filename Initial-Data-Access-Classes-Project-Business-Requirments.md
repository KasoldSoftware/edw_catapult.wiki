
<!-----
NEW: Check the "Suppress top comment" option to remove this info from the output.

Conversion time: 1.519 seconds.


Using this Markdown file:

1. Paste this output into your source file.
2. See the notes and action items below regarding this conversion run.
3. Check the rendered output (headings, lists, code blocks, tables) for proper
   formatting and use a linkchecker before you publish this page.

Conversion notes:

* Docs to Markdown version 1.0β31
* Fri Nov 05 2021 08:01:11 GMT-0700 (PDT)
* Source doc: Untitled document
* Tables are currently converted to HTML tables.
----->


**Executive Summary**

This page represents the definitive deliverables for the Initial Data Access Classes Project. This document supersedes all prior documents.

**Business Requirements**

This is a subproject of a larger project. The larger project doesn’t have a lot of documentation yet, so the idea here is to have someone create and document some classes that can later be integrated into the full application. I’m assuming that, following good OO design, the classes can be created without knowledge of the rest of the application.

You will be given some business requirements like the class accepts inputs and should kick out these outputs. Classes that need inputs are few actually. Most classes are just going to create database objects based on static SQL code. Some of that code is super lengthy so, just from a maintainability aspect, I would expect the Python files to be separate from the sql files, but I have no idea how you’d go about doing that. A major thing I’m looking for here is best practice because your code will set the tone for the entire rest of the project. I’ll be taking what you do and following that pattern for everything else.

Yes, these could simply be scripts, BUT, this is an entire application so it needs to be designed and built with that in mind.

The classes are going to create the following kinds of database objects:

Databases

Tables

Schemas

Stored procs

Functions

Views

One process actually populates a table with data.

The design will be totally left up to you.

**Deliverables**

A set of classes that execute the scripts indicated in the notes on scripts section.The class should include at a minimum.



1. Unit test with PyTest
2. Professional level logging of events.
3. Robust error handling.

This represents the minimum expectation. You should also take into account the requirements from the job listing in terms of the quality of the software expected. 

You do not have to worry about documentation with Sphinx or any kind of documentation.. That is not part of the deliverable.

**Deadline**

The deadline for this project is 12Nov21. Let me know if that is going to be a problem.

**Collaboration**

We are going to attempt collaboration solely on GitHub. In addition to this Wiki, there are Kanban Cards in the Projects section.

**Notes On Scripts**

The scripts can be found in edw-catapult\src\edw_catapult\Scripts\sqlserver. This is their original form. There is no reason for these scripts to stay in this form or in this folder. Implementation is fully up to you however, all source code belongs in edw-catapult\src\edw_catapult so the project can be properly deployed to PyPI.

Only implement the scripts in this table. If it’s not here, it was probably deprecated from the framework and I don’t want to use it going forward.** **


<table>
  <tr>
   <td><strong>Folder Name</strong>
   </td>
   <td><strong>File Name</strong>
   </td>
   <td><strong>Input</strong>
   </td>
   <td><strong>Notes</strong>
   </td>
  </tr>
  <tr>
   <td>01 Create Initial Databases
   </td>
   <td>01 CREATE DATABASE EDW
   </td>
   <td>Database Name, DSN
   </td>
   <td>The actual EDW is the only database in the framework that is allowed to be named by the user.
   </td>
  </tr>
  <tr>
   <td>01 Create Initial Databases
   </td>
   <td>02 CREATE DATABASE ODS
   </td>
   <td>DSN
   </td>
   <td>A lot of stuff depends on ODS existing.
   </td>
  </tr>
  <tr>
   <td>01 Create Initial Databases
   </td>
   <td>03 CREATE DATABASE Reporting
   </td>
   <td>DSN
   </td>
   <td> 
   </td>
  </tr>
  <tr>
   <td>01 Create Initial Databases
   </td>
   <td>05 CREATE INITIAL SCHEMAS
   </td>
   <td>Database Name, DSN
   </td>
   <td> 
   </td>
  </tr>
  <tr>
   <td>02 Date Dimension
   </td>
   <td>01 CREATE AND POPULATE DimMonth AND DimDate
   </td>
   <td>Database Name, DSN, Start Date, End Date
   </td>
   <td>There is a lot of customization in this file that we are going to just leave as defaults for now.
   </td>
  </tr>
  <tr>
   <td>02 Date Dimension
   </td>
   <td>02 add empty and error rows
   </td>
   <td>Database Name, DSN
   </td>
   <td>In the final application, there is no reason for this to be a separate script.
   </td>
  </tr>
  <tr>
   <td>02 Date Dimension
   </td>
   <td>03 ALTER TABLE DimDate ADD FiscalColumns
   </td>
   <td>Database Name, DSN, Type Of Calendar, FiscalYearStart, FiscalYear, last year, first leap year in period
   </td>
   <td>Read the comments very carefully on this one. That will better explain the inputs. The type of calendar can just be a flag with the default set to 4-5-4.
   </td>
  </tr>
  <tr>
   <td>03 Framework Objects
   </td>
   <td>02 CREATE TABLE TableLoadReport
   </td>
   <td>DSN
   </td>
   <td> 
   </td>
  </tr>
  <tr>
   <td>03 Framework Objects
   </td>
   <td>10 CREATE TABLE Tables
   </td>
   <td>DSN
   </td>
   <td> 
   </td>
  </tr>
  <tr>
   <td>03 Framework Objects
   </td>
   <td>11 CREATE TABLE LoadObservations
   </td>
   <td>DSN
   </td>
   <td> 
   </td>
  </tr>
  <tr>
   <td>03 Framework Objects
   </td>
   <td>12 CREATE VIEW RowCountLog
   </td>
   <td>DSN
   </td>
   <td> 
   </td>
  </tr>
  <tr>
   <td>03 Framework Objects
   </td>
   <td>13 CREATE VIEW ShowAdverseTableLoads
   </td>
   <td>DSN
   </td>
   <td> 
   </td>
  </tr>
  <tr>
   <td>03 Framework Objects
   </td>
   <td>17 CREATE FUNCTION udf_CleanDate
   </td>
   <td>DSN, Database Name
   </td>
   <td>This one is a little weird because IT goes in ODS, BUT it references a table in EDW so you have to pass the name of the data warehouse.
   </td>
  </tr>
</table>

