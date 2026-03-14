# documentation_unchained
Project for organizing and maintaining documentation for your project.

### How It Works
This is application provides a basic option for documenting your project 
without a lot of hassle.

1. Place images in the image directory
2. Place page text files in the pages directory
3. Page files will coincide with the page you want to document
4. Click the script to generate the documentation

### Option 
1. Generate simple html site page
2. Generate a pdf document

### Format

#### Images Directory

```bash
/images
  file.png
  file2.png
  file3.png
```

#### Pages Directory

```bash
/pages
  page1.txt
  page2.txt
  page3.txt
```

##### Page format

page example

H[1-6]:: Heading or title of section
DS:: Description Start marker
DE:: Description End marker


```bash

H1::Page 1

DS::
Description 
DE:: 

IMG:: fileNameOnly

```
