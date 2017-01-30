# Variable Naming Conventions:

## Constants

MDRT Style prefers all capital letters with underscores separating words for constant definitions.

    PAGE_WIDTH_INCHES = 8.5;

## Class Names

Class Names should be human readable, give an indication of their function, and use Camel Case, with the first letter capitalized.

    FileListBox
    MDRTConfig

## File Names

MDRT uses a variant of Hungarian notation for clarity when dealing with file names. 

    rootDir_path = uigetdir();
    backupFileName_str = 'backup.ext';
    backupFullFile     = fullfile(rootDir_path, backupFileName_str);
    backupFileFID      = open(backupFullFile)

## True/False - boolean

    bSaveFile = true;

