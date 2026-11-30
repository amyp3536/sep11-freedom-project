# Tool Learning Log

## Tool: **Phaser**

## Project: **SEP11 Freedom Project**

---

### 10/23/26:
I discovered the examples Phaser provided with its 2D games. I discovered the use of JavaScript and has features that develop characters, animation, movement, and background. For instance the code below shows how to code a background.

```js
function preload ()
{
    this.load.image('sky', 'assets/sky.png');
    this.load.image('ground', 'assets/platform.png');
    this.load.image('star', 'assets/star.png');
    this.load.image('bomb', 'assets/bomb.png');
    this.load.spritesheet('dude', 
        'assets/dude.png',
        { frameWidth: 32, frameHeight: 48 }
    );
}
```

### 11/03/26:
I went to phaser, read and stared tinkering with given code and changed things to really understand what it is and what each thing does. The code below shows what I have tinkerd. I changed numbers and scaling. 

```js
<!DOCTYPE html>
<html>
<head>
    <script src="https://cdn.jsdelivr.net/npm/phaser@3.85.2/dist/phaser-arcade-physics.min.js"></script>
</head>
<body>

    <script>
    class Example extends Phaser.Scene
    {
        preload ()
        {
            this.load.setBaseURL('https://cdn.phaserfiles.com/v385');

            this.load.image('sky', 'assets/skies/space3.png');
            this.load.image('logo', 'assets/sprites/phaser3-logo.png');
            this.load.image('red', 'assets/particles/red.png');
        }

        create ()
        {
            this.add.image(400, 300, 'sky');

            const particles = this.add.particles(0, 0, 'red', {
                speed: 100,
                scale: { start: 1, end: 0 },
                blendMode: 'ADD'
            });

            const logo = this.physics.add.image(400, 100, 'logo');

            logo.setVelocity(100, 200);
            logo.setBounce(1, 1);
            logo.setCollideWorldBounds(true);

            particles.startFollow(logo);
        }
    }

    const config = {
        type: Phaser.AUTO,
        width: 800,
        height: 600,
        scene: Example,
        physics: {
            default: 'arcade',
            arcade: {
                gravity: { y: 200 }
            }
        }
    };

    const game = new Phaser.Game(config);
    </script>

</body>
</html>
```
### 11/19/26
Through Phaser, I clicked the examples for animation and looked over the code and tickered with it to have a deeper understanding in how it works. 

```js
const animConfig = {
            key: 'walk',
            frames: 'walker',
            frameRate: 60,
            repeat: -1
        };
```

### 11/28/26
Skimming through the Phaser website, I discovered a code example of Camera and its positions. The code below shows me tinkering with the change in viewpoints. The use of conditionals helps me have a better understanding on how this works, allowing me to see the changes and code material.

```js
create () 
    {
        this.cameras.main.setBounds(0, 0, 1024, 2048);
    
        this.add.image(0, 0, 'map').setOrigin(0);
    
        this.cameras.main.setZoom(4);
        this.cameras.main.centerOn(0, 0);
    
        console.log(this.cameras.main.getScroll(767, 1096));
        
        this.text = this.add.text(304, 230).setText('Click to move').setScrollFactor(0);
        this.text.setShadow(1, 1, '#000000', 2);
    
        let pos = 0;
    
        this.input.on('pointerdown', function () {
    
            const cam = this.cameras.main;
    
            if (pos === 0)
            {
                cam.pan(767, 1096, 2000, 'Power2');
                pos++;
            }
            else if (pos === 1)
            {
                cam.pan(703, 1621, 2000, 'Elastic');
                pos++;
            }
            else if (pos === 2)
            {
                cam.pan(256, 623, 2000, 'Sine.easeInOut');
                pos++;
            }
            else if (pos === 3)
            {
                cam.pan(166, 304, 2000);
                pos++;
            }
            else if (pos === 4)
            {
                cam.pan(624, 158, 2000);
                pos++;
            }
            else if (pos === 5)
            {
                cam.pan(680, 330, 2000);
                pos++;
            }
            else if (pos === 6)
            {
                cam.pan(748, 488, 2000);
                pos++;
            }
            else if (pos === 7)
            {
                cam.pan(1003, 1719, 2000);
                pos = 0;
            }
    
        }, this);
    }

```

<!-- 
* Links you used today (websites, videos, etc)
* Things you tried, progress you made, etc
* Challenges, a-ha moments, etc
* Questions you still have
* What you're going to try next
-->
