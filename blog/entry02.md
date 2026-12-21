# Entry 2
##### 12/18/26

### Content 
For my freedom project, I decided to use Phaser to create my game. I chose Phaser because I wanted to make a 2D game, and it provides different features that allow me to create characters, backgrounds, and movement. I also liked that Phaser provides examples and tutorials that we can learn from. I looked through example codes to understand how different parts of a game are created. One thing I experimented with was the background and loading images into a game. I also experimented with changing numbers, scallling, speed, and other values to see how they effect the game. For instance, I changed the scale of particles and expiremnted with the logos movement and velocity. Here is an example of the code I experimented with:

```js
    const particles = this.add.particles(0, 0, 'red', {
                speed: 100,
                scale: { start: 1, end: 0 },
                blendMode: 'ADD'
            });

            const logo = this.physics.add.image(400, 100, 'logo');

            logo.setVelocity(100, 200);
            logo.setBounce(1, 1);
```
By changing these values, I saw the difference.

### EDP
I started by exploring Phaser and looking at examples to understand how games are made.I experimented with the code, changing the different values and tests the affects. 
### Skills
I practiced my coding skill by tinkering with the given code, it helped me with problem solving by testing different values and seeing how they affect the game.
[Next](entry02.md)

[Home](../README.md)

[Previous](entry01.md) | [Next](entry03.md)

[Home](../README.md)
