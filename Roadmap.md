These are the things I'm thinking about right now. I'm making them public so that if you have any thoughts or feedback, you can let me know. Users are already having a big impact on GoKibitz's development through their feature requests, and I'm immensely grateful for the good ideas they've contributed.

None of the things listed here are promises, obviously, and this roadmap is liable to change at any time.

## Near Future

### Sequences

Create an interactive mode for generating move sequences by clicking on the WGo player itself. It's a pain to construct sequences mentally. (Though there's a kind of perverse pleasure in it.)

### Implement WebSockets for updates, rather than relying on long polling

Right now comments, kifu list, recent comment list, notifications, etc are updated by a regular api poll, which is kind of an old school and wasteful way of doing things. Set up a simple websocket implementation system to make this better.

### Improve mobile experience

There are some pretty major issues on mobile right now, not least of which is that there are bugs just trying to focus on the inputs in the sign up / log in.

### Make goban sticky

I've resisted the more standard approach of making the comments panel internally scrollable, but it sucks if there are, say, ten comments or more on a move and when you read it the goban isn't even visible. We need to make the goban stay in view where possible, as well as make a situation that works well for mobile, possibly with a fixed-position toggle button that lets you toggle the goban in and out of view easily no matter where you are on the page.

### Allow private (unlisted) kifu

Not everybody needs to see every kifu you upload. Allow kifu to be uploaded that won't be listed. People can still comment on them if you give them the link, but neither the kifu nor their comments won't show up in a public feed.

### Remake the upload page

This should really just be a modal. The uploader we have now is slick but unnecessarily complicated. It would be better to have ways of automatically grabbing kifu from other go servers than to have so many features built around multiple file uploads.

### Dashboard

The kifu page has been the default dashboard of the app, but that's grown awkward. The homepage should become a dashboard as soon as you're logged in, and it should have panels of interesting activity. Recently commented on kifu, recent updates from me (new features), things like that.

### Aggregated recent comments feed

I really want to be able to create a recent comments feed that isn't blown away by bursts of commenting activity. If I'm going to give a review, I'll go in and add, say, thirty comments to a game all at once. That erases any one else's activity from the feed in a way that's not particularly helpful.

I want to be able to have a feed of the most recent 20 comment "chunks", where a chunk is a series of comments by one user on one kifu.

* cloudbrows commented on moves 14, 25, 36, and 45 of cloudbrows vs. someplayer
* darkseid commented on moves 13 and 14 of superman vs. galactus
* diogenes commented on move 201 of socrates vs. calicles

But doing this has proven far more challenging than I expected. If anyone can help me with the right Mongoose aggregation pipeline or Mongo mapreduce function to make this happen, I'd be much obliged.

## More Distant Future

Right now I'm just worrying about the near future.

## Feedback

Have any thoughts on these things, or ideas that aren't listed here? Let me know! [Email me](mailto:admin@gokibitz.com) or [hit me up on Twitter](https://twitter.com/gokibitz).