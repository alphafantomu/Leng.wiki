If you're looking for what droplets Leng provides, you can find them [here](https://github.com/alphafantomu/Leng/wiki).

## About
Droplets are class objects, (also called Leng objects) which are used internally with Leng to handle framework and API. All droplets can be created globally using `dropletName:new(...)` or `dropletName(...)`.

Droplets follow a tree system, you can see how they're arranged below.

* switch
* root
  * object
    * ui
    * physics
  * dataType
    * vector
    * color

## Variations
There are two variations of droplets, an internal droplet created and utilized by Leng referred to as a leng object and an external droplet created by leng packages, which may utilize or inherit properties of internal droplets.

## Usage
Droplets are essentially the classes that you can create instances from. You can call methods and check properties of each instance of a droplet, for instance a `physics` droplet will have it's own set of `x` and `y` coordinates than another `physics` droplet which can be accessed by `droplet.position.x` and `droplet.position.y`. In a tree branch, droplets that are along the more recent end of initialization will be the only droplet that initializes, to initialize it's superclasses which also can be found using `droplet.super`, if the object is part of the `root` superclass you may utilize root's `droplet:forceSuperclassInit(query, ...)`. The function allows for all, select or one superclass to be initialized for the object, depending on the query, more information on `root` can be found [here]().