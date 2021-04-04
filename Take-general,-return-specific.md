When taking a collection as input parameter, try using Collection<?>. Of course if you need to use a method of a specific collection type, such as, get(int), you must use that specific collection type.

```
void addBillingInfos(Collection<BillingInfo> billingInfos)
{
    ...
}
```

The type of the returned value should be as specific as it can be: a Set, a List, a Map, but never a Collection.

```
Set<BillingInfo> getFilteredBillingInfos()
{
    ...
}
```
