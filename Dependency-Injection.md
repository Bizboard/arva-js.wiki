We're not talking about package dependencies here. Dependency Injection in Arva is about being able to maintain the same instance of the same type of object in different part of the app. We use a forked version of Angular's [di.js](https://github.com/angular/di.js/).

This means that if two parts of the app uses the same data, it won't make two requests to the database on the server.

Starting out with an easy peasy example:

```javascript
import {View}        from 'arva-js/core/View.js';
import {Injection}   from 'arva-js/utils/Injection.js';
import {Tweets}      from './path/to/Tweets.js';

class NewsFeedView extends View{
     allTweets = Injection.get(Tweets, {orderBy: 'timestamp'});
...
}

```

The statement above is essentially equivalent of doing `allTweets = new Tweets({orderBy: 'timestamp'})`. The difference is that next time the same thing is requested, this will return the same instance of the object.


```javascript

//First time: the object is created
let allTweets = Injection.get(Tweets, {orderBy: 'timestamp'});

//Second time: the object is reused!
let someOtherTweets = Injection.get(Tweets, {orderBy: 'timestamp'});

console.log(allTweets === someOtherTweets); // True

//A new object is created here since arguments differ from last time.
let anotherSetOfTweets = Injection.get(Tweets, {orderBy: 'userId'});

console.log(allTweets === anotherSetOfTweets); // False

```

Heading on to a more pragmatic example, lets say that when viewing an individual tweet we still want to keep track of added tweets, so we can update some notification badges:


```javascript

class NewsFeedView extends View{
     allTweets = Injection.get(Tweets, {orderBy: 'timestamp'});
     //Display all the tweets here
}

class TweetView extends View{
     allTweets = Injection.get(Tweets, {orderBy: 'timestamp'});
     //Logic for updating notification badges when a new tweet has been added
}


```

There might be more complicated use cases. For example we might need to filter the tweets for explicit content. We might also need to limit our results to avoid downloading too much data from the database. What if we want to provide a set of general tweets, for all components of the app, without worrying about the specific arguments?

```javascript

import {provide}        from 'arva-js/utils/di/Decorators.js';
import {Tweets}         from './path/to/Tweets.js';

@provide(Tweets)
function processTweets() {
     let tweets = new Tweets({orderBy: 'timestamp', limitToFirst: 100});
     tweets = tweets.filter((tweet) => 
         !tweet.text.toLowerCase().includes('gosh darnit')));
     return tweets;
}

//Will use processTweets
let myTweets = Injection.get(Tweets);
let sameTweetsAgain = Injection.get(Tweets);
console.log(myTweets === sameTweetsAgain); // True

```


