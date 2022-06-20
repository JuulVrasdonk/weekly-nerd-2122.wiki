In this article I'm comparing Typescript to good old Javascript.

## What is Typescript? 
Typescript is a superset of Javascript. This means that regular Javascript is still it's foundation. But Typescript has some cool and handy features that regular Javascript doesn't have. We'll talk about those features in a bit. 

### Why is Typescript build? 
Regular Javascript has been the language of choice for many frontend and backend applications. But since the complexity of applications has grown over the years, the ability of Javascript to handle those sort applications hasn't. So Microsoft decided to build a 'better' version of Javascript, to keep up with the growing complexity of web applications. Typescript was born. 

## Typescipt's philosophy
So Typescript was build to help developers develop more complex web applications. Typescript does so by checking your code for errors before your code even runs. Normally you have to run your code to see if there are any errors in your code via the browser or terminal. 
Typescript changes that. Typescript shows you errors when they're typed, right in your code editor. This means no more clunky window changing and cumbersome saving and refreshing of your files and browser tabs. 

Example of Typescript error handling:  
<img src="https://github.com/JuulVrasdonk/weekly-nerd-2122/blob/master/Schermafbeelding%202022-06-19%20om%2019.41.42.png" alt="typescript error" width="350px" /> 

I'll explain why this is an error in Typescript later on in this article. 

This may seem like a small advantage to regular Javascript. But really think it through. Imagine you're working on a huge complex project. There is backend, frontend, multiple developers, a lot of data fetching and even more variables and parameters. When you want to add functionality to application, you very well may have to work with code of other developers. You have to use variables you haven't ever seen. There is a lot that can go wrong. In Javascript you'd only find out when you're running the code. This can mean that you've written a lot of code. Then check if it works. If there appears an error you have to go back to all the code you wrote. And try to find the error. Now, maybe you think, I could just run the code earlier to see if there are any errors. This can results in a lot window switching and console logging. 

So wouldn't it just be easier to get errors when you write them? 
Typescript does that.🙂

## Cons of typescript 
1. ### Strict types
Like seen in the picture above, Typescript makes use of something called strict types. This means that you can't reassign a number to variable that has been assigned to a string or any other type previously. That's the reason Typescript gave us an error in the image above. This rule takes away some freedom that regular Javascript has. However Typescript knows the type you're writing when declaring a variable the 'normal way'. 

This is the same as: 
```JS
const a: number;
```

as this: 

```JS
const a = 1;
```

<img src="https://github.com/JuulVrasdonk/weekly-nerd-2122/blob/master/code-example-strict.png" alt="code example" width="350px" /> 

2. ### Stict writing style
Typescript needs you to write your code in a certain way. Typescript wants you to end your variables with semicolon (;). And Typescript also has weird way of writing objects. 

```JS
export type Employee = {
  name: string;
  age: number;
  city: string;
  interests: string[];
};
```

In this examples we make a type alias which is an object. Inside of this object we declare what the types of the keys are. In normal Javascript we end a value with a comma. In Typescript we end a value with (again) a semicolon. 

I don't know if these are real disadvantages of Typescript. But they're certainly differences in comparison to Javascript.


## Sources
[What Is TypeScript? Pros and Cons of TypeScript vs. JavaScript](https://www.stxnext.com/blog/typescript-pros-cons-javascript/),
[TypeScript - The Basics](https://www.youtube.com/watch?v=ahCwqrYpIuM&t=230s),
[Typescript docs](https://www.typescriptlang.org/docs/handbook/typescript-in-5-minutes.html)