Previously we had been using React Router for routing the pages. However, due to some reasons the routing was improper leading to 404 errors. This issue was solved in the PR #21.

This is a PR for #14 and it does the following:

This is a well know problem in and this approach for fixing it is based on the docs, [here](https://create-react-app.dev/docs/deployment/#notes-on-client-side-routing)

Also, it is important to specify the ```"homepage": " "``` in ```package.json``` to our base website url before running the command ```npm run deploy```

More details on this problem can be found on StackOverflow, [webpack approach](https://stackoverflow.com/questions/43209666/react-router-v4-cannot-get-url) and [a very well explained reason doc.](https://stackoverflow.com/questions/27928372/react-router-urls-dont-work-when-refreshing-or-writing-manually)