Log4j is the industry-standard freeware logging tool for Java.

In our project we used Log4j 1.2.17

# Logging levels
| Log Level | Description |
|  :---  | :---  | 
| FATAL | Designates very severe error events <br> that will presumably lead the application to abort. |
| ERROR | Designates error events that might still allow <br> the application to continue running. <br> Usually will be logged in a `catch` block. |
| INFO | Designates informational messages that highlight the <br> progress of the application at coarse-grained level. |
| WARN | Designates potentially harmful situations. |
| DEBUG | Designates fine-grained informational events <br> that are most useful to debug an application. |
| TRACE | Designates finer-grained informational events <br> than the DEBUG. |

# Configuration file
Log4j will search for the configuration file in the classpath. It is recommended to place it in the resources folder.

If located in a different directory, add the following VM argument:
`-Dlog4j.configuration=/path/to/file`

# Add to maven
Add the following dependency to pom.xml file:
```xml
<dependency>
    <groupId>log4j</groupId>
    <artifactId>log4j</artifactId>
    <version>1.2.17</version>
</dependencies>
```

# Usage example
[Log4j Configuration Deep Dive](https://makotoconsulting.com/blog/-/blogs/log4j-configuration-deep-dive-video-?_33_redirect=https%3A%2F%2Fmakotoconsulting.com%3A443%2Fblog%3Fp_p_id%3D33%26p_p_lifecycle%3D0%26p_p_state%3Dnormal%26p_p_mode%3Dview%26p_p_col_id%3Dcolumn-1%26p_p_col_count%3D2%26_33_groupId%3D10184%26_33_keywords%3Dlog4j%26_33_struts_action%3D%252Fblogs%252Fsearch%26_33_redirect%3Dhttps%253A%252F%252Fmakotoconsulting.com%253A443%252Fblog%253Fp_p_id%253D33%2526p_p_lifecycle%253D0%2526p_p_state%253Dnormal%2526p_p_mode%253Dview%2526p_p_col_id%253Dcolumn-1%2526p_p_col_count%253D2%26_33_formDate%3D1491075159932)

# Learn more about Log4j
- [Logging and log4j.properties explained - Video](https://www.youtube.com/watch?v=-GkRuFU_sUg)
- [Log4j Configuration Deep Dive! - Video](https://www.youtube.com/watch?v=V8t6hKjbIgg)
- [tutorials point - log4j Tutorial](https://www.tutorialspoint.com/log4j/index.htm)

# Log4j 2
- [Apache Log4j 2](https://logging.apache.org/log4j/2.x/)
- [Migrating from Log4j 1.x](https://logging.apache.org/log4j/2.x/manual/migration.html)