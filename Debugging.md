OTR provides PolicyResolverProfiler class to retrieve info about timing and policy resolution including prioricy and nesting.

Specify PolicyResolverProfiler::PRIORITY_DETAILS to get all policies and their priorities of each property.

## Example

```php
use Indaxia\OTR\Annotations\PolicyResolverProfiler;

$pr = new PolicyResolverProfiler(PolicyResolverProfiler::PRIORITY_DETAILS);

$result = $e->toArray($policy, null, $pr);
```

`$pr->results` will contain strings like:
```shell
Indaxia\OTR\Tests\Transformable\ToPolicyRelationsTest::testValuesWithLocalPolicy profiling:
        [To] 0.000616: Relations.id -> Auto (p 0.01)
            - Auto (p 0.01)

        [To] 0.000814: Relations.oneA -> Custom (p 0.5)
            - Auto (p 0.01)
            - Custom (p 0.5)

            [To] 0.001094: Simple.id -> Auto (p 0.001)
                - Auto (p 0.001)

            [To] 0.001185: Simple.value -> Auto (p 0.001)
                - Auto (p 0.001)

        [To] 0.001408: Relations.oneB -> Skip (p 0.9)
            - Auto (p 0.01)
            - Auto (p 0.01)
            - Skip (p 0.9)

        [To] 0.001689: Relations.oneC -> Auto (p 0.1)
            - Skip (p 0.09)
            - Auto (p 0.01)
            - Auto (p 0.1)

            [To] 0.001730: Simple.id -> Auto (p 0.01)
                - Auto (p 0.01)

            [To] 0.001756: Simple.value -> Auto (p 0.01)
                - Auto (p 0.01)

        [To] 0.001965: Relations.oneD -> Auto (p 0.1)
            - Skip (p 0.09)
            - Auto (p 0.01)
            - Auto (p 0.1)

            [To] 0.002003: Simple.id -> Auto (p 0.01)
                - Auto (p 0.01)

            [To] 0.002028: Simple.value -> Auto (p 0.01)
                - Auto (p 0.01)

        [To] 0.002254: Relations.oneE -> Skip (p 0.09)
            - Skip (p 0.09)
            - Auto (p 0.01)

        [To] 0.002471: Relations.oneF -> Skip (p 0.09)
            - Skip (p 0.09)
            - Auto (p 0.01)

        [To] 0.002778: Relations.manyA -> Skip (p 0.9)
            - Auto (p 0.01)
            - Skip (p 0.9)

        [To] 0.003094: Relations.manyB -> FetchPaginate (p 0.2)
            - FetchPaginate (p 0.02)
            - Auto (p 0.01)
            - FetchPaginate (p 0.2)

            [To] 0.003138: Simple.id -> Auto (p 0.001)
                - Auto (p 0.001)

            [To] 0.003163: Simple.value -> Auto (p 0.001)
                - Auto (p 0.001)

        [To] 0.003536: Relations.manyC -> Auto (p 0.1)
            - FetchPaginate (p 0.02)
            - Auto (p 0.01)
            - Auto (p 0.1)

            [To] 0.003607: Simple.id -> Auto (p 0.01)
                - Auto (p 0.01)

            [To] 0.003634: Simple.value -> Auto (p 0.01)
                - Auto (p 0.01)

            [To] 0.003664: Simple.id -> Auto (p 0.01)
                - Auto (p 0.01)

            [To] 0.003689: Simple.value -> Auto (p 0.01)
                - Auto (p 0.01)

            [To] 0.003717: Simple.id -> Auto (p 0.01)
                - Auto (p 0.01)

            [To] 0.003741: Simple.value -> Auto (p 0.01)
                - Auto (p 0.01)

        [To] 0.004037: Relations.manyD -> Skip (p 0.09)
            - Skip (p 0.09)
            - Auto (p 0.01)

        [To] 0.004522: Relations.manyE -> Skip (p 0.09)
            - Skip (p 0.09)
            - Auto (p 0.01)

        [To] 0.004838: Relations.manyF -> Skip (p 0.09)
            - Skip (p 0.09)
            - Auto (p 0.01)

        [To] 0.005025: Relations.deep -> Auto (p 0.1)
            - Auto (p 0.01)
            - Auto (p 0.01)
            - Auto (p 0.1) {...}(6)

            [To] 0.005067: Relations.id -> Auto (p 0.01)
                - Auto (p 0.01)

            [To] 0.005099: Relations.oneA -> Auto (p 0.1)
                - Auto (p 0.01)
                - Auto (p 0.1) {...}(1)

                [To] 0.005129: Simple.id -> Auto (p 0.01)
                    - Auto (p 0.01)

                [To] 0.005160: Simple.value -> Custom (p 0.5)
                    - Auto (p 0.01)
                    - Custom (p 0.5)
```