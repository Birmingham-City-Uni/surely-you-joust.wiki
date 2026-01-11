Title card/ music/sfx:
Once the core gameplay loop was finished and functional I began adding in more secondary features. Firstly I developed the title card by making a new scene and designing a new basic ui canvas layout, after this I reused the same menu code that I produced earlier,

<img width="605" height="603" alt="image" src="https://github.com/user-attachments/assets/ca4aafc9-802d-4bb2-ac9f-93f030cf4a92" />
(scene manager script)

 then I created a secondary UI canvas working the same functionally as the as combat menu allowing the player to move between each scene and exit the game. Music and sfx was something I thought would be significantly harder to implement but the process was much smoother and quicker than I originally thought, the first step I took was finding different tracks for each scene, (the music I decided on was all used from a free use stock music site called no copyright music (https://www.no-copyright-music.com/cinematic/))  I tried to find cinematic epic sounding music as I thought it would fit the intended effect of the scene, whilst at times the tracks doesn’t suit the gameplay it does do a sufficient enough job to create an epic feeling, once the music had been decided I began to implement them into the project through a audio source within unity and due to them being background music I didn’t need to add any scripts to help it function properly instead just moving around a few audio setting, then placing the music on loop this was slightly different when adding the sfx as I couldn’t just place them in the background and set it on a constant loop as they needed conditions that would activate and de-activate  at certain times. I found 3 different sounds effects in total, a footstep, an armour clinking and  crab walking sound, for most of the sound effects I used https://pixabay.com/sound-effects apart from the crab sounds as I instead used a YouTube video instead as I couldn’t find a sound that would work well enough. I ended using the sound from this youtuber https://www.youtube.com/@SoundLibrary1 
once all the sounds were decided implementation was the next step, I first placed each audio source into editor then put the activation on the player input meaning  as long as the player pressed a certain button the sound effect would continue but as soon as the system recognized the player not pressing down a certain button the sound effects would stop overall

<img width="732" height="791" alt="image" src="https://github.com/user-attachments/assets/c533db05-5573-4bd5-b9bd-33b94dad1832" />
<img width="483" height="272" alt="image" src="https://github.com/user-attachments/assets/c855b755-64e0-4be8-b6fc-8039a404864e" />
(sfx script)

 I’m quite happy with the sound effects even if they are a bit badly audio mixed within the game requiring some volume adjustment on the players end, they do still help uplift the game tonally.

**Ui rework/ procedurally generated coins**
The coin aspect of the game was a last minute addition to the game to fulfil 2 different aspects of the rubric, collectables and procedural generation, to do this I produced a rough coin asset, made a simple texture within unity then created a coin counter as a constant UI piece within the game most of these aspects are not the strongest aspects of the game and probably do require polishing but due to time restraint is impossible to, the first thing I did script-wise was make the coin destroy it self when interacting with the player once this was done then I wanted it update a coin value and change a ui element this was easily done, it left 1 aspect, procedural generation something I thought was going to be significantly harder but ended up relatively easy, firstly I worked on spawning the coins through a few vector 3s and a instantiate, the vector3 decided spread whilst the instantiate started the spawning creating a coin clone every frame, this was obviously not ideal so I created a coin count to stop too many coin spawning, locking it at 50 through a if statement. Within this if statement it would also update a coin count variable, then to get it spawn more when a coin would disappear, least that was the plan, but the statement only did initial spawn, making me produce a secondary if statement to achieve this. Another problem I ran into was spawn area as I had to spend a considerable amount of time editing the spawn area, as either it would on spawn on part of the map or off the map leaving them unobtainable, eventually I worked out the right coordinates.

<img width="664" height="550" alt="image" src="https://github.com/user-attachments/assets/87bb0393-bb16-426e-9d0f-f29ddf62476d" />
(coin destruction script)

<img width="1259" height="809" alt="image" src="https://github.com/user-attachments/assets/ede6cdbe-9e50-4065-8025-af70a6f2bb45" />
<img width="751" height="398" alt="image" src="https://github.com/user-attachments/assets/fb4f9790-ed52-4a22-9cc2-bf5f50f9c1b5" />
(coin generation script)

 Next thing I wanted to do was to save your coin score between scene, I initially experimented with some save scripts, but the result was very mixed with mild success at most, it also ended up with a lot of other system breaking due to it so I decided to scrap it due to time. 
To improve the game visually I began producing 2d pixel artworks to work as my ui to escape from the basic blocky look they had in there placeholder state, whilst I did produce all the assets I needed they did turn out less than satisfactory looking out of place and ugly in certain contexts of the game but once again due to time constraints I had to move on.

<img width="500" height="500" alt="exit" src="https://github.com/user-attachments/assets/17fc4337-41f2-4442-a1b3-68bcc9989108" />
<img width="500" height="500" alt="New Piskel-1 png (13)" src="https://github.com/user-attachments/assets/38ddacf4-4b26-4ba6-977f-dc7526cc8246" />
<img width="500" height="500" alt="New Piskel-1 png (15)" src="https://github.com/user-attachments/assets/38e37e41-8625-42c4-9b66-7d3a8d1979b1" />
<img width="500" height="500" alt="New Piskel-1 png (14)" src="https://github.com/user-attachments/assets/f3038e73-4b8f-4651-b4c4-c5800a08d335" />
<img width="500" height="500" alt="New Piskel-1 png (16)" src="https://github.com/user-attachments/assets/73d97ac1-d797-44c7-bf44-4f750b6144d2" />
<img width="500" height="500" alt="New Piskel-1 png (17)" src="https://github.com/user-attachments/assets/32927139-5e30-44de-8cc9-3e4bf3d5fcc1" />
<img width="500" height="500" alt="New Piskel-1 png (18)" src="https://github.com/user-attachments/assets/176104f6-9875-4cb0-9f74-50528a1f701a" />
<img width="500" height="500" alt="New Piskel-1 png (19)" src="https://github.com/user-attachments/assets/3d025b3f-e21a-452e-8691-c65998c9edc1" />
<img width="500" height="500" alt="New Piskel-1 png (2)" src="https://github.com/user-attachments/assets/ad7fdb87-60ea-476d-a5a2-cfc3ed8ae8ef" />
<img width="500" height="500" alt="New Piskel-1 png (4)" src="https://github.com/user-attachments/assets/2705c248-a19c-4cca-8e74-564ffca3c8ab" />
<img width="500" height="500" alt="New Piskel-1 png (5)" src="https://github.com/user-attachments/assets/72ac9ca8-c791-4e81-a909-83f8ab16365a" />
<img width="500" height="500" alt="New Piskel-1 png (6)" src="https://github.com/user-attachments/assets/15e3f833-1d4d-420d-b37a-381ef816c02c" />
<img width="500" height="500" alt="New Piskel-1 png (7)" src="https://github.com/user-attachments/assets/e02e4993-33ba-4f79-a962-d1a2765ec050" />
<img width="500" height="500" alt="New Piskel-1 png (11)" src="https://github.com/user-attachments/assets/d094eda0-bfb0-4990-88cc-c1cab1042f03" />
<img width="500" height="500" alt="New Piskel-1 png (12)" src="https://github.com/user-attachments/assets/c43bccd0-30cb-480c-8da1-4b8e3fde0135" />
<img width="500" height="500" alt="New Piskel-1 png (8)" src="https://github.com/user-attachments/assets/336ee06a-1cf3-47ec-80ce-bdfa61e98f09" />
<img width="500" height="500" alt="New Piskel-1 png (9)" src="https://github.com/user-attachments/assets/81a4d664-650d-42e6-acb1-5b224898ebf3" />
<img width="500" height="500" alt="New Piskel-1 png (10)" src="https://github.com/user-attachments/assets/603e52f3-14ec-412c-b48f-dee3d2992c9c" />
<img width="500" height="500" alt="start" src="https://github.com/user-attachments/assets/ad9dc6dc-fb46-4b38-bacb-d2a4e0c5aba6" />

 During this stage I also made a parallax background for my title card to do this I imported an old script and reworked it to work off mouse position rather than player position, then it was just adjusting settings between the layers to make it look less Janky.

<img width="1107" height="585" alt="image" src="https://github.com/user-attachments/assets/28ee88df-34ee-4047-b633-d69aa1156bab" />
(parralax script)