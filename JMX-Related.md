Welcome to the technote-jmx wiki!
# Techs used
    org.apache.commons.configuration.Configuration
    #getString("environment")
The class is used to read property data

    com.google.inject.AbstractModule
    #configure()
The `configure()` is overridden and is used to bind interface to concrete class and other initialization
    #bind

ex)

    bind(JedisPool[].class).annotatedWith(com.google.inject.name.Names.named(name)).toInstance(poolTable);
    bind(JedisEventBus.class);





# Header 1
text 1
test 2

test 3
 
test 4
## Header 2
> blockquotes

### Header 3
* unordered list1
* unordered list2
- unordered list3
- unordered list4
+ unordered list5
+ unordered list6
 

1 ordered list

2 ordered list

    code block

starting horizontal rules
---
ending horizontal rules

*emphasis*

**strong emphasis**

<http://test.org>
