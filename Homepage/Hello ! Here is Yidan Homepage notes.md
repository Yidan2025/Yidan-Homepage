# Hello ! Here is Yidan Homepage notes

1. about files :

   Structure (HTML), Style (CSS), and Interactivity (JavaScript)

2. adress :

   interactive-homepage/          
   ├─ index.html                  
   └─ assets/
      ├─ css/
      │  └─ style.css             
      ├─ js/
      │  └─ main.js               
      └─ img/
         └─ profile.jpg           (photos or pictures)

3. 

4. | 标签           | 英文解释                                                     | 中文解释                                     | 典型用途                               |
   | -------------- | ------------------------------------------------------------ | -------------------------------------------- | -------------------------------------- |
   | `<header>`     | Represents introductory content, usually a group of introductory or navigational aids. | 表示引导性内容，通常包含标题、logo、导航等。 | 网页或分区的头部，例如页面标题和菜单。 |
   | `<footer>`     | Represents the footer for its nearest sectioning content or the whole page. | 表示页脚，可以是整个页面或某个部分的结尾。   | 页脚信息：版权、联系方式、相关链接。   |
   | `<nav>`        | Represents a section of navigation links.                    | 表示导航链接的区域。                         | 网站的菜单栏、目录、分页链接。         |
   | `<section>`    | Defines a standalone section of content, usually with a heading. | 定义独立的主题区块，通常带标题。             | “关于我”、“项目”、“小组合作”等模块。   |
   | `<article>`    | Represents a self-contained piece of content, intended to be independently distributable. | 表示一段独立、可单独发布的内容。             | 博客文章、新闻报道、论坛帖子。         |
   | `<aside>`      | Represents content indirectly related to the main content.   | 表示与主要内容相关但非核心的部分。           | 侧栏、附加信息、广告、推荐文章。       |
   | `<main>`       | Represents the dominant content of the document.             | 表示页面的主要内容。                         | 页面主体（排除导航、页脚、侧栏）。     |
   | `<figure>`     | Represents self-contained content, often with a caption.     | 表示独立的媒体内容，通常配合说明文字。       | 图片、图表、代码块。                   |
   | `<figcaption>` | Caption or legend for the content of a `<figure>`.           | `<figure>` 的说明文字。                      | 图片说明、图表标题。                   |
   | `<address>`    | Represents contact information.                              | 表示联系信息。                               | 作者署名、联系方式、地址。             |



<!-- ABOUT !!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!! -->
         <section id="about" class = "section container">
            <h2>About</h2>
            <p>
                Lorem ipsum dolor sit amet, consectetur adipiscing elit. Donec quis faucibus nisi. Sed
        dictum eros ac magna malesuada, vel lacinia neque iaculis. Fusce non nisl risus.
        (nothing)
            </p>
         </section>


          <!-- PROJECTS !!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!! -->
         <section id= "projects" class = "section container">
            <h2>Projects</h2>
            <ul class = "card">
                <li class="card">
                    <h3>Lorem Project 1</h3>
                    <p>Lorem ipsum dolor sit amet, consectetur adipiscing elit. Donec sed lacus vel velit
              malesuada blandit.(nothing)</p>
                    <a class="btn" href="#" target ="_blank" rel="noopener">View</a>
                    <!-- a:achor for hyperlink
                         class="btn":button
                         href="#":# is for a reality adress
                         target="_blank":open new pages
                         rel="noopener":for safe with target
                         view: visible link to click on--->
                </li>
    
            <ul class = "card">
                <li class="card">
                    <h3>Lorem Project 2</h3>
                    <p>Lorem ipsum dolor sit amet, consectetur adipiscing elit. Donec sed lacus vel velit
              malesuada blandit.(nothing)</p>
                    <a class="btn" href="#" target ="_blank" rel="noopener">View</a>
                </li>
            </ul>   
         </section>


          <!-- TEAM WORK !!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!! -->
           <section id="group-work" class="section container">  
      <h2>Group Work</h2> 
      <p>
        Lorem ipsum dolor sit amet, consectetur adipiscing elit. Aliquam at ligula id dui posuere
        malesuada. Integer porta libero sit amet lectus commodo, nec commodo eros venenatis.(nothing)
      </p> 