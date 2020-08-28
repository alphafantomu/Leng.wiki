## Things To Know
Leng is a project designed specifically for the [LÖVE framework](https://love2d.org/). It depends on this framework, but also It has required dependencies, such as [`Yonaba/30log`](https://github.com/Yonaba/30log). However you do not have to download the dependencies as the releases provide them for you.

## Release Download
When a stable version ready to be used, you may find a release [here](https://github.com/alphafantomu/Leng/releases).

## Dependencies
* [`Yonaba/30log`](https://github.com/Yonaba/30log)

## Installation
Within the release package you downloaded earlier, there will be a few things, the `leng` folder which is the main framework and API for leng, and everything else is a dependency for `leng` such as `30log.lua`.

Locate your game project directory, and simply unzip the contents of the release package into the directory with `main.lua`. `leng` and it's dependencies should be in the same directory as your project's `main.lua` file.

## Usage
Now that you have installed leng successfully (probably), now it's time to use it.
```lua
local leng = require'leng';
```

You will be able to access all of leng's API and framework through the require, but know that global variables are also declared when you require leng, such as `class()` provided by `Yonaba/30log`, and different core droplets the leng API uses like `color`, `physics`, `ui`, `object` etc.

If you would like to know what leng offers, you can go [here](https://github.com/alphafantomu/Leng/wiki#core). <br>
If you want to find the core droplets that are globally defined by leng, you can go [here](https://github.com/alphafantomu/Leng/wiki#droplets). <br>
You want to know more about leng's internals more? You can find them [here](https://github.com/alphafantomu/Leng/wiki#about).
