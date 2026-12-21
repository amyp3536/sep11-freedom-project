# Entry 2
##### 12/18/26

### Content 
For my freedom project, I wanted to continue to build on the code I used in my previous entry and started looking more into what different lines of code actually do and how changing their values affects the game. So, I changed the logo size by using `setScale().
`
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
