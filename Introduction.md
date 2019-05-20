Before diving into the code, let's understand the high level idea.

# Representation

## Basic idea

A help system is a tree, where each node represent a page of the help, that the user can visualize.

Each page is linked to several child pages. Depending on the choice of the user, the next page is displayed to him.

![](https://user-images.githubusercontent.com/22237185/58003999-12220c00-7b1d-11e9-921f-f908687144e3.png)

In this example, the user start from Page 1, and depending on his choice, he can go to Page 2 or Page 3.

## Link back to parents

To make this help system easier to naviguate, we want to add some path back to parents, so the user can as well choose to come back one step before. 

![](https://user-images.githubusercontent.com/22237185/58006319-c4100700-7b22-11e9-979d-c802f243ddf2.png)

---

We also add the idea of "root", so the user can come back to the beginning easily.

![](https://user-images.githubusercontent.com/22237185/58006335-cd996f00-7b22-11e9-919c-3c2100619e42.png)

## Dynamic content with callbacks

## More input from the user !

## Multiple-choice links