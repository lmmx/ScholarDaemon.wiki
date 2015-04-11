## Workflow blueprint

* `Gmail Scholar Alerts and Pubmed, biorXiv, arXiv, PeerJ Preprints, (...) RSS feeds to IFTTT`
* `IFTTT to `[`IFTTNode`](https://github.com/sebauer/if-this-then-node)
* `IFTTN to `[`dat`](http://dat-data.com/)
* `dat to `[`S3 blob`](https://github.com/jb55/s3-blob-store) <small>(*binary large object* i.e. a file on an AWS server)</small>
* `S3 blob file change to AWS Lambda trigger`
* `AWS Lambda to [AWS Lambda function containing] self-contained GScholar Alerts bot R script(s)`
  * 'scale' up as many bots as you like
  * for example Wnt pathway bot, component bots could retweet to avoid duplication and pose interesting links for extended reading
    * e.g. β-catenin noted in abstract of a paper ∴ marked as Wnt pathway paper ∴ tweeted by Wnt pathway account, RT from β-catenin account

---

Obviously potential for more subtle setup - must be useful, not spam, a fun new mode of interaction with the literature. Time limitations against course work, though such a biological network management tool could easily find application away from this toy problem.

<code>TBC</code>

* [April 2015 blog post on dat/EDA](http://biochemistri.es/dat-bids)
* [AWS Lambda AKA Node.js meets IFTTT as a service!](http://blog.jeffdouglas.com/2015/01/29/aws-lambda-aka-node-js-meets-ifttt-as-a-service/) by Jeff Douglas
  * Sebastian Bauer's [If This Then Node](https://github.com/sebauer/if-this-then-node) on GitHub
  * William Casarin's [s3-blob-store](https://github.com/jb55/s3-blob-store)
  * [dat project](http://dat-data.com/)
* [Max Ogden's dat talk at UK Gov. Digital Service](https://www.youtube.com/watch?v=9n8sGD4Qncs) (40 mins) and [slides](http://maxogden.github.io/slides/dat-intro-talk)
* [Create a Lambda function](https://us-west-2.console.aws.amazon.com/lambda/home?region=us-west-2#/create) (AWS)
* Execution time must be [60 seconds max.](http://stackoverflow.com/a/27644777/2668831)

### See also:

* [Human Protein Tweetbots](jasonya.com/wp/human-protein-tweetbots/) by Jason McDermott
* [Browser-Side Amazon S3 Uploads, Using CORS and JavaScript](https://news.ycombinator.com/item?id=4465484)