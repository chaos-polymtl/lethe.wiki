Check the [utils](https://github.com/lethe-cfd/lethe-utils) folder for additional cases, scripts, `geo` files and meshes.

# Wiki

Edition with Markdown wiki: [Markdown Cheatsheet](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet) and [Synthax guidance](https://docs.microsoft.com/en-us/azure/devops/project/wiki/markdown-guidance?view=azure-devops).

## Images

Add in the `git` project:
1. Clone the wiki `git` project locally:

           git clone https://github.com/lethe-cfd/lethe.wiki.git

     * NB: if previously cloned, go to `lethe.wiki` folder and pull:
     `git pull`
1. Navigate to `lethe.wiki/images` and create a sub-folder to organize the images (ex/ `myPage`)
1. Copy/paste the images in the new subfolder (ex/ `myFolder`)
1. Add it to the `git` project: 

           git add images/myFolder/*
           git commit -m "added images for page myPage"
           git push

Use the image in a wiki page with the html code (allow to define the width in pixel):

       <img src="./images/myFolder/image.png" width="800">

## Table of content

## Equations

Special characters in the text: `&alpha;` gives &alpha;