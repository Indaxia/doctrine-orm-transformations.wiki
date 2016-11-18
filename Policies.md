# General

## Policy\Auto
Combines [Policy\To\Auto](Policies#policytoauto) and [Policy\From\Auto](Policies#policyfromauto) together.

Automatically decides what to store, it typically uses getter/setter of the field.

Global policy: the same behaviour when field isn't specified.

Local policy: overrides and ignores all the global policy parameters. 


## Policy\Skip
Combines [Policy\To\Skip](Policies#policytoskip) and [Policy\From\Skip](Policies#policyfromskip) together.

Skips the field in both [ITransformabe::fromArray](fromArray) and [ITransformabe::toArray](toArray).

# To
These policies are used in [ITransformabe::toArray](toArray) and ignored in [ITransformabe::fromArray](fromArray).

## Policy\To\Auto
Automatically decides what to store, it typically uses getter/setter 

Global policy: the same behaviour when field isn't specified.

Local policy: overrides and ignores all the global policy parameters. 

## Policy\To\Custom
Uses closure to override the default formatting behaviour.

### Methods
```php
    /** Sets closure to format the SCALAR field.
     * @param \Closure $handler function($value, $columnType)
     *      The $value is passed to closure BEFORE any transformation.
     *      $columnType can be one of Doctrine DBAL types or null for non-doctrine type.
     *      @see http://docs.doctrine-project.org/projects/doctrine-dbal/en/latest/reference/types.html#mapping-matrix
     *      The closure function MUST return a new value that will be placed at the result array.
     * 
     * @return Custom */
    public function format(\Closure $handler) {
        $this->format = $handler;
        return $this;
    }
    
    /** Sets closure to transform the RELATION (Entity or Collection) field into array.
     * @param \Closure $handler function($original, $transformed)
     *      $original can be an Entity, Collection or null
     *      $transformed is a transformation result, it can be changed and returned.
     *      The closure function MUST return a new value that will be placed at the result array.
     * 
     * @return Custom */
    public function transform(\Closure $handler) {
        $this->transform = $handler;
        return $this;
    }    
```

## Policy\To\FetchPaginate
Sets the fetch offset and limit for the result collection.

It works with OneToMany and ManyToMany associations ONLY!

It works effectively when "fetch" option is set to "EXTRA_LAZY" - sends offset and limit instruction directly to the database.

@see http://docs.doctrine-project.org/projects/doctrine-orm/en/latest/tutorials/extra-lazy-associations.html

It's not inherited from parent's global policy.

It's not inherited from parent's policy (!). Specify inside() to change behaviour.


## Policy\To\FormatDateTime

## Policy\To\KeepDateTime

## Policy\To\Skip

# From
These policies are used in [ITransformabe::fromArray](fromArray) and ignored in [ITransformabe::toArray](toArray).

## Policy\From\Auto
Automatically decides what to store, it typically uses getter/setter of the field.

Global policy: the same behaviour when field isn't specified.

Local policy: overrides and ignores all the global policy parameters. 


## Policy\From\Custom

## Policy\From\DenyNew

## Policy\From\DenyUnset

## Policy\From\DenyUpdate

## Policy\From\DenyNewUnset
Use it to combine [DenyNew](Policies#policyfromdenynew) and [DenyUnset](Policies#policyfromdenyunset).

Keep in mind that DenyFrom policies are not merged automatically.

## Policy\From\DenyNewUpdate
Use it to combine [DenyNew](Policies#policyfromdenynew) and [DenyUpdate](Policies#policyfromdenyupdate).

Keep in mind that DenyFrom policies are not merged automatically.

## Policy\From\DenyUnsetUpdate
Use it to combine [DenyUnset](Policies#policyfromdenyunset) and [DenyUpdate](Policies#policyfromdenyupdate).

Keep in mind that DenyFrom policies are not merged automatically.

## Policy\From\Skip