#### Boolean

As of 0.0.14, SneaQL supports boolean values. You can specify a boolean literal using `true` or `false` as show below:

```
/*-assign varname true-*/
```

Note that you do not need to put `true` in single quotes.

When performing comparisons, you can use either true/false... one of several string literals... or a 0/1 integer to compare against a boolean:

```
/*-exit_if :varname = true-*/
/*-exit_if :varname = 't'-*/
/*-exit_if :varname = 'true'-*/
/*-exit_if :varname = 1-*/
```
Note that one of the comparators must be a boolean value. The following example will *not* work because both values are string literals, which will cause them to be compared as strings:

```
--DOES NOT WORK...
--strings are only converted to boolean
--if the other value is an actual boolean object
/*-assign varname 'true'-*/
/*-exit_if :varname = 't'-*/
```

#### Dates and Timestamps

As of 0.0.15, SneaQL supports dates and timestamps for comparison.  Here are some considerations for using these data types:

* Date or timestamp fields returned from database queries will be converted to a jruby Time object for use in comparisons.
* When performing a comparison, you can compare your date/timestamp field to another date/timestamp, or to a string that can be parsed into a jruby Time object.