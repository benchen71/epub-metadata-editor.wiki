# Welcome to the EPUB Metadata Editor wiki!

On this page, you will find some program usage assistance.

## Batch Operations

"Replace field" now includes field tokens, allowing for more complicated replacements.

The most useful fields are:
* %CurrentContents% (the current contents of the field)
* %CURRENTCONTENTS% (the current contents of the field, all in uppercase)
* %currentcontents% (the current contents of the field, all in lowercase)
* %CurrentContentsTitleCase% (all words in the current contents except for small words [defined by clicking the "Edit" link adjacent to Title] will be capitalised) and
* %CurrentContentsTitleCaseAll% (all words in the currrent context will be capitalised)
which can be used to apply various cases to fields.

However, the content of some other fields can also be used. For example, to make book titles that are part of a series sort together and in the correct sequence, check the Title box and put

%Series% - %SeriesIndex%. %CurrentContents%

in the replacement text area. Alternatively, instead of %Series% you could put an appropriate abbreviation. For example,

HP%SeriesIndex%. %CurrentContents%

for the Harry Potter series.

WARNING: Using these field tokens could seriously alter your metadata. Use at own risk!

## Command Line Options

EPubMetadataEditorConsole.exe can be used to extract individual fields from an EPUB file. It can therefore be incorporated into BATCH file operations.

EPubMetadataEditorConsole.exe "filename" -extract fieldname

Available fieldnames:
 Title
 TitleFileAs
 Creator
 CreatorFileAs
 CreatorRole
 SecondCreator
 SecondCreatorFileAs
 SecondCreatorRole
 Series
 SeriesIndex
 Description
 Publisher
 Date
 Subject
 Type
 Format
 Identifier
 IdentifierScheme
 Source
 Language
 Cover
 Version
