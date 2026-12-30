# Twitter Dashboard (GridGain)

A real-time dashboard over the public Twitter sample stream, built in 2013–2014 to demonstrate [GridGain](https://www.gridgain.com/)'s in-memory streaming and in-memory database (GridGain 6.x, before most of it was donated to Apache as [Apache Ignite](https://ignite.apache.org/)).

> **Status:** archived. Last updated August 2014. It depends on GridGain 6.1.9, Spring 3.2, Tomcat 7 and the Twitter v1.1 streaming API, which has since been shut down, so it won't run as-is. It's kept as a record of the demo.

A later sibling project built the same idea on the Hortonworks Data Platform (Kafka, Storm, Solr).

![Dashboard screen](https://raw.githubusercontent.com/wiki/timveil/twitter-dashboard-gridgain/images/dashboard.png)

## What it did

The Twitter sample stream carries roughly 1% of public tweets. To mimic something closer to firehose volume, the app replayed each incoming event through a configurable **multiplier**. Tweets and hashtags were streamed into GridGain, which kept:

- the most recent 1,000,000 tweets in an in-memory database (searchable from the Search page)
- sliding windows of the top hashtags over the last 1, 5 and 10 minutes
- running counts of the top tweeters

The web UI pushed updates to the browser over [Atmosphere](https://github.com/Atmosphere/atmosphere) (long polling / websockets). There were three screens:

- **Dashboard**: totals and top-N tables
- **Search**: search the tweets held in memory
- **Admin** (`/ingest`): start the stream for a set number of minutes at a chosen multiplier

More screenshots are on the [wiki](https://github.com/timveil/twitter-dashboard-gridgain/wiki).

## Modules

| Module | Purpose |
|---|---|
| `core` | Domain model (`Tweet`, `HashTag`), the streaming stages that push data into windows and caches, compute closures/reducers for the top-N queries, and the GridGain Spring config (`grid-gain.xml`) |
| `node` | A standalone GridGain node (`StartNode`), packaged as a distribution, for adding grid members beyond the one embedded in the web app |
| `web` | Spring MVC + Apache Tiles web app: dashboard, search, and ingest controllers, plus a Spring Social Twitter client |

## Running it (historical)

These were the steps when it worked. They're preserved for reference.

1. Prerequisites: JDK 8, Tomcat 7, Maven 3.2, and a Twitter developer account.
2. Switch Tomcat's 8080 connector to NIO (`protocol="org.apache.coyote.http11.Http11NioProtocol"`) so Atmosphere can hold connections open.
3. Copy `web/src/main/resources/twitter-dashboard.properties` to your home directory and fill in your Twitter consumer key/secret and access token/secret.
4. Run `mvn package` from the root and deploy the resulting WAR to Tomcat.
5. Open `http://localhost:8080/ingest` to start streaming, then go to `/dashboard`.

To add more grid nodes, run `dashboard.node.StartNode` with `-DGRIDGAIN_JETTY_PORT=8090` (or any free port) to avoid clashing with Tomcat.
