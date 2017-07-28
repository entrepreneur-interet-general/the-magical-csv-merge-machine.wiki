# What it can do

This API provides different services to describe, clean and merge tabular data.

# How it works

## Projects

Data is stored and transformed in "projects". There are two types of projects:

- **Normalization**: Deals with operations (inference or transforms) that act on a **single file**. In particular you can:
     - **Upload the file** to work on
     - **Infer missing values**: probabilistacally detect if your file has values that represent missing values: *NR*, *NA*, *XXX*, *---*, etc.
     - **Replace missing values**: replace missing value representations by empty strings
     - **Infer column types**: assign a label to the columns
     - **Recode types**: normalize column values according to the given types
     - **Dedupe**: Detect duplicate rows in the file. (NB: requires some labelled data that can be generated in the interface)


- **Link**: Aligns a "source" (dirty) file with a "referential" (clean). **Link projects take as input two Normalization projects** (one as "source", one as "referential"):
     - **Select project**: Select what Normalization project to use a "source" or "referential"
     - (**Upload training data**)
     - **Infer reference restriction**: Using the training pairs provided, looks for common words in the reference matches (for example, all reference matches contain "High School")
     - **Perform reference restriction**: Restrict reference file to rows that contain words returned by Infer reference restriction. This is useful to make the match process faster and more precise
     - **Link**: Link each line in the "source" file to a line in the "referential"


# Examples