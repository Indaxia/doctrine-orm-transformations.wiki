Converts and fills Entity's fields (including nested Entity and Collection) to the values from the given array.

# Scalar Types
OTR checks scalar type and sets the property to it's value using write accessor method (setter).

## datetime, datetimez, date, time
Any date and/or time type must be in [JavaScript ISO8601 format](https://developer.mozilla.org/en/docs/Web/JavaScript/Reference/Global_Objects/Date/toISOString), a [PHP DateTime object](http://php.net/class.datetime) or null (if the column has nullable flag);
Example: `"2099-12-31T23:59:59.000Z"`

## array
When using 'array' ORM type it throws Exceptions\FromArrayException to avoid [CVE-2015-0231](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2015-0231) exploit.

To ignore this check use PolicyResolver::IGNORE_CVE_2015_0231 option:
```php
use Indaxia\OTR\Annotations\PolicyResolver;

// ...
$pr = new PolicyResolver(PolicyResolver::IGNORE_CVE_2015_0231);

$result = $e->fromArray($data, $entityManger, null, null, $pr);
```

## simple_array
This type is converted as any array type with one exception: https://github.com/doctrine/doctrine2/issues/4673

OTR has a fix for that - it saves empty array as [null] and loads it as empty array again. To enable this fix instantiate a new PolicyResolver with the option SIMPLE_ARRAY_FIX:
```php
use Indaxia\OTR\Annotations\PolicyResolver;

// ...
$pr = new PolicyResolver(PolicyResolver::SIMPLE_ARRAY_FIX);

$result = $e->fromArray($data, $entityManger, null, null, $pr);
```

## blob
OTR reads BLOB type as stream. It creates a new stream using fopen('php://memory','r+') if the input is a string.