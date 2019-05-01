# Search Guard 2 and 5 are End of Life (EOL)

Search Guard 2 and 5 are [End of Life (EOL)](https://docs.search-guard.com/latest/eol-policy) and will no longer receive new features, bugfixes or security updates. Please update to Elasticsearch 6.7 or above.

This page is outdated. Please refer to the [Search Guard Documentation](https://docs.search-guard.com)

# Download

* For Elasticsearch 6 this module comes already bundled with Search Guard 6

* [Download for Search Guard 2 and Elasticsearch 2.3.x](http://oss.sonatype.org/service/local/artifact/maven/content?c=jar-with-dependencies&r=releases&g=com.floragunn&a=dlic-search-guard-rest-api&v=2.3-4)

* [Download for Search Guard 2 and Elasticsearch 2.4.x](http://oss.sonatype.org/service/local/artifact/maven/content?c=jar-with-dependencies&r=releases&g=com.floragunn&a=dlic-search-guard-rest-api&v=2.4-4)

* [Download for Search Guard 5 and Elasticsearch 5.0.x](http://oss.sonatype.org/service/local/artifact/maven/content?c=jar-with-dependencies&r=releases&g=com.floragunn&a=dlic-search-guard-rest-api&v=5.0-4)

* [Download for Search Guard 5 and Elasticsearch 5.1.x](http://oss.sonatype.org/service/local/artifact/maven/content?c=jar-with-dependencies&r=releases&g=com.floragunn&a=dlic-search-guard-rest-api&v=5.1-4)

* [Download for Search Guard 5 and Elasticsearch 5.2.x](http://oss.sonatype.org/service/local/artifact/maven/content?c=jar-with-dependencies&r=releases&g=com.floragunn&a=dlic-search-guard-rest-api&v=5.2-4)

* [Download for Search Guard 5 and Elasticsearch 5.3.0/5.3.1/5.3.2/5.4.0](http://oss.sonatype.org/service/local/artifact/maven/content?c=jar-with-dependencies&r=releases&g=com.floragunn&a=dlic-search-guard-rest-api&v=5.3-4)

* [Download for Search Guard 5 and Elasticsearch 5.3.3/5.4.1/5.4.2/5.4.3/5.5.x/5.6.x](http://oss.sonatype.org/service/local/artifact/maven/content?c=jar-with-dependencies&r=releases&g=com.floragunn&a=dlic-search-guard-rest-api&v=5.3-6)

* [Download for Search Guard 5 and Elasticsearch 5.6.14 and SG 19.3](http://oss.sonatype.org/service/local/artifact/maven/content?c=jar-with-dependencies&r=releases&g=com.floragunn&a=dlic-search-guard-rest-api&v=5.3-7) which contains a fix to make REST API reporting correct HTTP return status when used concurrently


All versions:
[Maven central](http://search.maven.org/#search%7Cgav%7C1%7Cg%3A%22com.floragunn%22%20AND%20a%3A%22dlic-search-guard-rest-api%22)

## Installation
* Copy the .jar file into the ``plugins/search-guard-2/`` or ``plugins/search-guard-5/`` on all nodes
* Restart all nodes

## Detailed Documentation
* https://github.com/floragunncom/search-guard-docs/blob/master/managementapi.md