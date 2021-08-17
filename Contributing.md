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

For now, the only way to have a table of content in Markdown github synthax is by doing it manually. These tools can also be used to generate it:
 * online: https://ecotrust-canada.github.io/markdown-toc/
 * offline: https://github.com/ekalinin/github-markdown-toc

## Equations

Special characters in the text: `&alpha;` gives &alpha;

LaTeX equations can be formatted using a special tweak:
`![<your_equation>](https://latex.codecogs.com/svg.latex?<your_equation>)`

In the generated `https`, there should be no spaces: remove spaces in your equation, or add `&space;` in the link if necessary (see example 2 below). For simplicity, it can be done easily in any text editor.

Examples:
 1. `![i^2=-1](https://latex.codecogs.com/svg.latex?i^2=-1)`
    * gives: ![i^2=-1](https://latex.codecogs.com/svg.latex?i^2=-1)

 2. `![df=\frac{\partial f}{\partial t}](https://latex.codecogs.com/svg.latex?df=\frac{\partial&space;f}{\partial&space;t})`
    * gives: ![df=\frac{\partial f}{\partial t}](https://latex.codecogs.com/svg.latex?df=\frac{\partial&space;f}{\partial&space;t})

 3. `![\rho\left[\frac{\partial \bar{u}}{\partial t} + \bar{u}\cdot\bar{\nabla} \bar{u} \right] = - \bar{\nabla} \bar{p} + \mu \bar{\nabla}^2 \bar{u} + \rho \bar{g}](https://latex.codecogs.com/svg.latex?&space;\rho\left[\frac{\partial&space;\bar{u}}{\partial&space;t}&space;+&space;\bar{u}\cdot\bar{\nabla}&space;\bar{u}\right]&space;=&space;-&space;\bar{\nabla}&space;\bar{p}&space;+&space;\mu&space;\bar{\nabla}^2&space;\bar{u}&space;+&space;\rho&space;\bar{g})`
    * gives: ![\rho\left[\frac{\partial \bar{u}}{\partial t} + \bar{u}\cdot\bar{\nabla} \bar{u} \right] = - \bar{\nabla} \bar{p} + \mu \bar{\nabla}^2 \bar{u} + \rho \bar{g}](https://latex.codecogs.com/svg.latex?&space;\rho\left[\frac{\partial&space;\bar{u}}{\partial&space;t}&space;+&space;\bar{u}\cdot\bar{\nabla}&space;\bar{u}\right]&space;=&space;-&space;\bar{\nabla}&space;\bar{p}&space;+&space;\mu&space;\bar{\nabla}^2&space;\bar{u}&space;+&space;\rho&space;\bar{g})

## Code
Default language: `<pre><code> your_code </code></pre>` or ` ``` your_code ``` `

Python syntax highlight: ` ```python your_code ``` `

C++ syntax highlight: ` ```c++ your_code ``` `

Examples:
 1. ` ```python
for i in range(5):
  print(i)
``` `
    * gives: 
```python
for i in range(5):
  print(i)
```
 2. ` ```c++
for (int i = 0 ; i<5 ; i++)
{
 std::cout << i << std::endl;
}
``` `
    * gives: 
```c++
for (int i = 0 ; i<5 ; i++)
{
 std::cout << i << std::endl;
}
```

## Tables
<pre><code>
| My | Beautiful | Table |
| ------------- |:-------------:| -----:|
| left-aligned | centered | right-aligned |
| tables | are | rendered |
| with | automatic | strip |
</pre></code>

Gives:
| My | Beautiful | Table |
| ------------- |:-------------:| -----:|
| left-aligned | centered | right-aligned |
| tables | are | rendered |
| with | automatic | strip |
