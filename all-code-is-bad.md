# All Code is Bad

### Preface 
This is a standard rant my coworkers and companions are exposed to. I even have a little slide show that goes with it when I present it. I have adapted it to be more usable as an article.

### All Code is Bad
All code is bad. If you've ever written code, you've created something you're not proud of right now. Given enough time, you won't be proud of that amazing thing you created last week.

If you've ever thought "that line is perfect, nobody will ever need to touch it." It's ok, I did too once.

But every line of code you write (literally every single line) will be the subject of maintenance at some point.

  - Programming languages evolve over time
    - New features will be added
    - Old features will be deprecated
  - Vulnerabilities will be found
    - In frameworks you used
    - In the web server or API gateway you sit behind
    - Probably even in your code
  - Your project will evolve over time
    - User behavior can change
    - Requirements can change
    - Patterns that are fine today may be cumbersome in 5 years
  - Human languages change over time
    - That variable name you wrote last week might become a slur in 2045

  ![A meme of Spongebob and Patrick.
  Patrick: How much tech debt can one little project make?
  Spongebob: Opens trashcan revealing bad variable names.
  Spongebob: Points at a trash pile of patterns getting cumbersome.
  Spongebob: Opens a fridge of code made obsolete by new language features.
  Spongebob: Pulls off the couch cover to reveal use cases changing over time.
  Spongebob: Tears the wallpaper to reveal code that's been mutating for years.
  Spongebob: Opens the window and shows patrick the massive growing data layer outside. A bulldozer is loading the data into a dump truck representing a data pipeline.](./code-rot.png)

### Other People's Code is Much Worse
You're starting a new project. You find an opinionated framework that depends on 37 other packages that will do the hard work for you. It will guide you to that sweet sweet minimum viable product faster than ever.

Or you just need to pad strings to a certain length for a legacy flat file format. So you find a tiny package to do it for you.

Don't use it.


  - Every dependency you have will be need updating at some point.
    - Sometimes this will require you to rewrite half of your application.
  - People's whims can take down an entire project you were relying on.
    - Like the authors of [faker](https://dev.to/snyk/the-npm-faker-package-and-the-unexpected-demise-of-open-source-libraries-593j) or [left-pad](https://en.wikipedia.org/wiki/Npm_left-pad_incident) taking down their projects.
  - Licenses will change
    - [redis](https://www.theregister.com/software/2024/03/22/redis-tightens-its-license-terms-pleasing-no-one/1078405) and [terraform](https://www.rackspace.com/blog/why-terraform-licensing-shift-matters-and-what-comes-next) are two recent-ish examples.
  - Malicious maintainers will get access to something and publish a bad packages.
    - This is becoming more common after the [xz incident](https://en.wikipedia.org/wiki/XZ_Utils_backdoor) thanks to LLMs being able to create thousands of PRs a day.
  - Package managers and supply chains will be attacked.
    - All it takes is the right person's ssh key getting popped or their browser profile being stolen. This is becoming [more common](https://cybernews.com/security/npm-packages-with-millions-downloads-compromised/).
  - Hostile takeovers will happen.
    - Like with [ruby](https://www.dorokhovich.com/blog/ruby-crisis-takeover).

![A meme of Spongebob, Patrick and Squidward talking.
Squidward: You should use left-pad instead of writing this yourself.
Patrick: Why would I use a package when I can write 1 line of code?
Spongebob: It's because he's afraid of writing the code himself.
Squidward: No it isn't!
Patrick: Look I'm looping this list.
Spongebob: Stop it patrick you're scaring him!](./left-pad.png)


### Abstraction Layers - A Paradox
Are you missing expertise in X? Did you find a package promising to do X for you?

**DO NOT USE IT.**

If you don't know how to deal with X now, imagine how much you'll hate it when:
 - This package's behavior changes on you
 - You start working with another language that doesn't have this package
 - This package stops being maintained and you need to switch to something else.

 You can learn SQL once, or you can learn 30 different ORMs and query builders over your career.

![A meme of Plankton and a customer interracting.
Customer: You said querying databases was hard.
Plankton: It is hard. And?
Customer: So you made this ORM. The customer holds up a burger.
Plankton: Yeah it's easier than writing queries.
Customer: Presenting the disgusting burger with flies circling it, a sock and nailshanging out of it. You think this is easier?
Plankton: Set based operations scare me.](./orms.png)

### So What Do I Do?

Reducing maintenance effort is the long term game. Writing the code is the easy part. Tech debt can grind an entire company to a halt.

Let's be real. You probably shouldn't write your own database driver or graphics acceleration framework. And you're going to have to write some code to get things done.

When it comes to writing your own code: Just do the thing. Solve the problem in front of you without creating unnecessary complexity. Do you need that interface, base class, and implementation? Or can you just write a function?

When it comes to dependencies, think about it. Is this package helping you? Is it solving a tiny problem that would be fun for you to solve anyway? Is it harming you by abstracting something you should be gaining expertise in?
