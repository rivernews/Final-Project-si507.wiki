## Goal

- Phase 1: scraper
- Phase 2: data pipeline & storage
- Phase 3: NLP analysis

### Directions (rolling update)

- Time series support for rating.
- Comments support in database.
- Enhanced metrics scrapping, e.g. company size, comment amount etc.
- Data scraping on rating comments.
- Streamlined scrapping. (If manual scrapping is fast enough, this step can be done later)
- NLP analysis on rating comments.

## Specification
- Consider do a re-write, or at least some sort of refactoring to optimimize the code base for better maintainability.
- Project requirements:
    - Must be able to run browser scraper
    - Must be able to be automated. [Need to consider the degree of automation] [From scrape to store data in database?] [to Kafka?] [Or store in S3? Cuz data is accumulative] [Do we need a UI to handle manual work? Like company list input, from a html-base web page, or other kind of data form like csv/tsv]
    - Must be able to run on cloud
    - Great to use other languages than Python. Node/Javascript is great. Java might do as well.
    - Great to take advantage of new tech, like NoSQL, MongoDB, GraphQL, Elasticsearch, etc.

## Architecture design

**Scraper**
Selenium + (Java/NodeJS/Python/Go?)

**Database**
SQL: SQLite/Postgres?
NoSQL: MongoDB?
S3

**Platform**
Java Spring/NodeJs/Go?
API?
UI?

### Discussion

Which language to use for the platform? Basically we have three major components: scraper, data pipeline and store, NLP. Let's see the ideal language / framework for each:
- Scraper: Selenium-**Java** > Selenium-NodeJS > Selenium-Python > Selenium-Golang > Selenium-Ruby / Selenium-C#
- Data pipeline: Java/Python/Golang?/NodeJS?
- Data store, database, S3 adapter: Java/Python/Golang/NodeJS
- NLP: Python no doubt has largest library ecosystem. But not necessarily have to have all components using Python. You can just use Python while reading data from S3, then use NLP from there.
- UI (web/cloud server/task management): Python(Django)/Java(Spring)/NodeJS(Express)/Golang.

It'd be great if everything can be in same language, but after discussion the NLP can be decoupled from discussion. Let's just consider scraper & data part. Ideally, we can just use Java for all. However, we are concerned of memory consumption. It'd be great if Selenium can work well for golang. Why don't we try that?