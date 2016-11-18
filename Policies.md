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

## Policy\To\Custom

## Policy\To\FetchPaginate

## Policy\To\FormatDateTime

## Policy\To\KeepDateTime

## Policy\To\Skip

# From
These policies are used in [ITransformabe::fromArray](fromArray) and ignored in [ITransformabe::toArray](toArray).

## Policy\From\Auto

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