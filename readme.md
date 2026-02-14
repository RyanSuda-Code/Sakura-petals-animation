# Sakura petals animation

I created a reusable sakura petals animation for future use 

## My process

I started by creating a div container for the petals, and used span as the petals itself. 

The first problem I faced was that the petals was visible at the top of the screen lined up. To fix that problem, I made the petals itself have an opacity of 0 so they would be basically invisible at the start of the loading process or animation. I then added an opacity of 0.5/1 in the keyframes so when the animation starts or the petals starts falling it will be visible to the users.

sample-syntax:

```css
.petals span {
    position: absolute;
    width: 14px;
    height: 18px;
    background: #f3b6cc;
    border-radius: 50% 50% 50% 0;
    opacity: 0.5;
    filter: blur(0.4px);
    transform: rotate(45deg);
    animation: fall 18s linear infinite;
    opacity: 0;
    border: 1px red solid;
}


@keyframes fall {
    0% {
        transform: translate(-20px, -10vh) rotate(0deg);
        opacity: 0;
    }

    10% {
        opacity: 0.5;
    }

    90% {
        opacity: 0.5;
    }

    100% {
        transform: translate(-10px, 120vh) rotate(360deg);
        opacity: 0;
    }
}
```

For the petals to have different position, I used the left css property and made sure they have different percentage values to not overlap each other. To make the falling effect to have a natural feel to it, I added an animation-delay and duration and made them have differnt values for them not to start at the same time and not have the same length of time for the animation to end its cycle.

sample-syntax:

```css
.petals span:nth-child(1) {
    left: 5%;
    animation-duration: 18s;
    animation-delay: 0s;
    width: 12px;
}

.petals span:nth-child(2) {
    left: 15%;
    animation-duration: 15s;
    animation-delay: 4s;
}

.petals span:nth-child(3) {
    left: 30%;
    animation-duration: 20s;
    animation-delay: 2s;
    width: 16px;
}

.petals span:nth-child(4) {
    left: 45%;
    animation-duration: 17s;
    animation-delay: 6s;
}

.petals span:nth-child(5) {
    left: 60%;
    animation-duration: 19s;
    animation-delay: 3s;
}
```

###links

- Live Site URL: [Add live site URL here](https://your-live-site-url.com)