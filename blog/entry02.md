# Entry 2
##### 12/18/26

### Content 
For my freedom project, I wanted to continue to build on the code I used in my previous entry and started looking more into what different lines of code actually do and how changing their values affects the game. So, I changed the logo size by using `setScale().
` , I learned that this changes the image size depending on the number. I also changed the velocity of the logo which controls how fast it moves horizontally and vertically. Another thing I experimented was the speed of the particle and saw the affect of the particle’s movement. 

```js
    const particles = this.add.particles(0, 0, 'red', {
                speed: 200,
                scale: { start: 1, end: 0 },
                blendMode: 'ADD'
            });

            const logo = 
    logo.setScale(0.5);
    this.physics.add.image(400, 100, 'logo');

            logo.setVelocity(200, 100);
            logo.setBounce(1, 1);
```
By changing these values, I started understanding how different functions can control the appearance and movement.

### EDP
My engineering design process is to continue experimenting with my code and testing different changes and observe how the changes affect the game, which helps me understand and improve.

### Skills
I continue practicing my coding skills
and becoming familiar with Phaser. I also gained the skill of problem solving by changing values and seeing how the inputs affect the code.

[Previous](entry01.md) | [Next](entry03.md)

[Home](../README.md)
