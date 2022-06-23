# The 5 sprints

## Sprint 1

My group and I had a meeting with our client 'Femke van Zeijl' from Legacy | The Historical and Environmental Group of Nigeria. She explained about the purpose of Legacy and what information they have about the Ilojo Bar:

**Blueprints of the Ilojo Bar:**

[ilojo-bar-measured-drawings.pdf](https://github.com/juliandecloe/ilojo-bar/files/8861407/ILOJO.BAR.MEASURED.DRAWINGS.-.ILOJO.BAR-TEK_nov-2011_A4.Booklet.pdf)

**Images of the Ilojo Bar:**

[historic-pictures.zip](https://github.com/juliandecloe/ilojo-bar/files/8861440/historic-pictures.zip)

**The Stories:**

[stories-of-ilojo-bar.pdf](https://github.com/juliandecloe/ilojo-bar/files/8861466/telling.new.stories.of.ilojo.bar-an.invitation.pdf)

van Zeijl also gave us an idea on what the virtual monument should/could be and what she had in mind. She wants a virtual version of the building and when you click on a window you would see a story and be able to read it.


My teammate (Pepijn Jong) and I made a debrief of all the information we got from van Zeijl the day before. After that we gave the debrief to the contact person (Sophie van der Burg) so she could send it to van Zeijl. Van Zeijl then checked if everyone understood what she wanted.

[Debriefing Ilojo Bar - Julian en Pepijn.pdf](https://github.com/juliandecloe/ilojo-bar/files/8861546/Debriefing.Ilojo.Bar.-.Julian.en.Pepijn.pdf)


We also started working on different kinds of concepts. We didn't want just one idea, so we brainstormed and eventually came up with two different concepts:

<img width="763" alt="concepts" src="https://user-images.githubusercontent.com/70694320/172618932-aeba94e2-81e6-44d4-a353-adfe4d547b9c.png">


## Sprint 2

We realised that we didn't have time to create a whole 3D model of the Ilojo bar, so we decided to look on Fiver to find someone that could make a 3D model. After looking for a while we found one not too expensive who could make low poly 3D buildings. She asked us to make a debrief of how the building should look.

[fiver-3d-model-debrief.pdf](https://github.com/juliandecloe/ilojo-bar/files/8868802/fiver-3d-model-debrief.pdf)


I started learning how to use Three.js. I had no idea where to start, so I used a [Youtube tutorial](https://youtu.be/8jP4xpga6yY) to get the hang of the basics. After messing around with it for a while I realised it is not that hard. You just have to get used to the build in functions and how to use it.

If you want to see how I learned Three.js, check out my Weekly Nerds article:

[https://github.com/juliandecloe/weekly-nerd-2122/wiki/Three.js](https://github.com/juliandecloe/weekly-nerd-2122/wiki/Three.js)

After messing around with the basics of Three.js, I started practicing with loading 3D models in three.js. This was a dramatic experience. I tried multiple tutorials and searched the internet for so long. But nothing I tried worked. For some reason it kept giving errors. Eventually I saw a solution on [stackoverflow](https://stackoverflow.com/questions/59719623/gltfloader-error-cannot-read-property-itemstart-of-undefined). Someone stated that the GLTFLoader library should always match with the Three.js library. Eventually I found someone who gave a right combination of Three.js and GLTFLoader. After that all the errors where gone and I loaded my first 3D model (a GLTF file) into my website.

The time is finally here. The 3D model of the Ilojo bar is finished. It looks way better than we expected it too:

![Ilojo Bar 3D](https://user-images.githubusercontent.com/70694320/172816988-4a3c5dea-806c-42b0-9bdc-e8bda8ba324f.png)

Eventually I loaded the 3D model into the website using three.js. This went well, except for the fact that the lighting was really off. So it took me some time to find the right lighting. I first used `THREE.Pointlight`. The problem with this term is that it gave light from one direction with an extreme reflection. This reflection was really annoying to look at, so after some searching I found another term `THREE.HemisphereLight` which lights the 3D model from every side without any extreme reflection.

<img width="1440" alt="3D-in-web" src="https://user-images.githubusercontent.com/70694320/172818555-0af7a7a5-a0ed-47c9-b59e-1ffaa875645c.png">

At 1pm we had another meeting with van Zeijl. We presented what we've been working on and she was really enthusiastic about our concept and what we've been working on.


## Sprint 3

During this sprint I started working on the Prismic.io API. I used the stories from 

## Sprint 4

## Sprint 5
