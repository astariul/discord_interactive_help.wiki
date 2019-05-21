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

Our system is cool, but our system is static.

We want to make it more dynamic. For example, let's say we want to display a page with the user's name and role in it.
We are gonna need callbacks !

![](https://user-images.githubusercontent.com/22237185/58009134-bf4e5180-7b28-11e9-9fd4-f5652e37fa79.png)

As we can see, callbacks need to be called "in-between" 2 pages, allowing the callback to modify the content of the next page dynamically.

## More input from the user !

Now we have a help system with the possibility to display dynamic content through callbacks. That's great, but let's not stop here !

Our system allow the user to naviguate through pages using choices (Page 2 or Page 3 for example).

## Multiple-choice links