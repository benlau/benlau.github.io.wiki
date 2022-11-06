<!--
Joplin Website Export Tool | y223a / abv2a 
//-->

Joplin Garden Worker is a tool to export notes from Joplin to build a digital garden website. Unlike the traditional personal blog that publishes a set of articles in a reversed chronological order, the digital garden is a lot like a wiki with evolving ideas connected by links.

This tool support exporting to a Github Wiki or Hugo Static Site Generator.

Demo sites:
- Hugo: [Unlimited Build Works](https://benlau.github.io/)
- Github Wiki: [benlau.github.io Wiki](https://github.com/benlau/benlau.github.io/wiki)

## Features
- Exported tag filtered notes from Joplin
- Export to Hugo / Github Wiki
- Support link transclusion
- Support running custom script
	- e.g show backlinks on a note

## Use-cases
1. Build digital garden
2. Build a website of books 
3. Update the markdown document inside a software project

# Installation

```bash
git clone xxxx
cd xxxx
npm install -g
```

That will install jgw command line program on your machine.

# Getting Started By a Sample Project

To create your digital garden, you need to choose the engine used. Currently, two kinds of engines are supported: GitHub Wiki / Hugo.

And then create a `config.yaml` to store your perferences. You may provides a `hooks.js` to run script during the generation process to customize the behaviour.

A sample config for building a Hugo website is available at `samples/hugo`. You need to install the hugo command line tool first. (The instruction)

Preparation:

```bash
cd samples/hugo/example-site
git clone xxxxxx
```

The Usage:

## Obtain the API key

To access your Data in Joplin, you need to get the API KEY. You may run the following commands:

```bash
$ cd samples/hugo
$ jgw auth 
```
- [ ] Example output

And then you could launch Joplin and it should show a dialog to ask to grant permission for the request if you have web clipper enabled. ([The instruction]). Accept the request then it will write a `.auth` file to store the API . If you holding the project inside a version control system like git. Please don't commit this file.

## Export the site

```bash
$ jgw export example-site
xxx
```
- [ ] Example Output

Run the above command to export the site to hugo. If it is showing that `0 notes exported`. It isalright because you may not have any notes with the tag "jgw-demo". Open the Joplin , and random tag a note you would like to export. Then rerun the above command.

```
cd samples/hugo/example-site
hugo server -D
```

Open the http://localhost:1313 in your browser. It should show a digital garden with notes exported from your Joplin. 


# Configuration

The Joplin Garden Worker supports exporting a site and customizing the generation process. It needs to hold the configuration and script inside a project folder.

The flow:

```mermaid
graph LR
Joplin --> ProjectFolder(Project Folder <br/>config.yaml<br/>metadata.yaml)
ProjectFolder --> SiteFolder
```

Each project should contain at least 3 files:

## config.yaml

Example:

```yaml
engine: hugo
hugoOptions:
  outputAsFolder: true
defaultFolder: garden
stripHtmlComments: true
includeTags:
 - jgw
```

- engine: The type of engine used. Available choices: githubwiki/hugo
- inclucedTags: It is an array of tags. Only the note with the tags will be exported.
- hugoOptions: Hugo specific options. 
	- outputAsFolder: A option for Hugo only. By default, the garden worker generates a note in the format of `${folder}/${note-title}.md`. If outputAsFolder was set, it will become `${folder}/${note-title}/index.md`. It is designed to support Hugo theme that will show the featured image. The default value is true.
- defaultFolder: The default output folder of a note. 
- stripHtmlComments: If it is true , HTML comment blocks are removed from the exported note.
 
## metadata.yaml

This file contains the exported notes metadata. For example, garden worker generate the URL of an exported note according to the title. To perverse the URL to be changed by the title modification, garden worker stores the URL into this file. 

## hooks.js

You may customize the generation process by writing your own script inside hooks.js

Example Usage:

- Set tags of the exported note
- Re-render the content (e.g remove private note)
- Append a footer to a specific note with a specific tag

[[ Link to Example]]

# Commands

## Obtain the Joplin API Key

```bash
jgw auth
```

## Update the metadata.yaml

The `metadata.yaml` stores the metadata of the exported notes. Sometimes you may not want to export the notes directly and only updates the metadata.yaml to have a preview of changes. You may run this command:

```bash
jgw update
```

## Exporting the site


This command exports the notes to the target folder and it will also update the metadata.yaml

```bash
jgw export OUTPUT_FOLDER
```


# Todo
- [ ] User Guide
- [ ] Sample projects
- [ ] Code clean
- [ ] Release
- [x] Backlinks
- [x] Support mermaid 
- [x] Hide commented text
- [x] Export Graphics
- [x] Export to Github Wiki
- [x] Export to Static Site Generator
- [x] Test Chinese Title
- [x] Open Graph Support

## Future
- [ ] Support to export and download non-image files
- [ ] Link Graph Generation


# Resources
- [Customized Hugo Theme for digital gardening projects.](https://github.com/benlau/hugo-digital-garden-theme)

# Tests
## Link

Links:
- [Logitech MX Master 3 Mouse](logitech-mx-master-3-mouse)
- [Logitech K380 Bluetooth Keyboard](logitech-k380-bluetooth-keyboard)

Chinese Links
- [盲目清零，徒勞無功](盲目清零，徒勞無功)

## Mermaid

```mermaid
graph LR 
A --> B
```

## Code

```javascript
console.log("test")
```

## Images

![External Links](https://user-images.githubusercontent.com/82716/193397815-c3cbfa48-0507-4341-8125-2bdb63877b3c.png)

## Comment

It should hide commented section.

e.g
```
<!--
Comment
//-->
```

## Embed other note

Embed the "About Ben Lau" page

Syntax: ! [xx] (:/ID)

I am a conceptor, maker, and full-stack developer who keeps building open-source projects and thinks that the purpose of life is to create. 



This site is my digital garden, a place to share and grow idea. You may find my working projects and evergreen notes here. The content come from my notes in Joplin. I write a [Joplin Web Export Tool](joplin-website-export-tool) to convert to Hugo (Static Site Generator). I hope you will find some interesting stuff here.



This site is powered by [Joplin](https://joplinapp.org/), [Hugo](https://gohugo.io/) and [Hugo Theme for digital gardening projects](https://github.com/paulmartins/hugo-digital-garden-theme).

* * *

如果說廣東話能夠代表香港人，那麼我認為中英夾雜的語言也有香港的味道，所以這個網站也會採用這個形式⋯⋯這是場面話，作為數位花園的一個特徵是為自己而寫，用中文還是英文其實是看心情及難度，寫技術的東西是英文比較快，寫心情概念還是母語會比較輕鬆。




