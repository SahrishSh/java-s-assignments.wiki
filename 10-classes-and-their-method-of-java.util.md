1.static java.util.List
intersection(java.util.List list1, java.util.List list2) 
          Returns a new list containing all elements that are contained in both given lists.
public static java.util.List intersection(java.util.List list1,
                                          java.util.List list2)
Returns a new list containing all elements that are contained in both given lists.
Parameters:
list1 - the first list
list2 - the second list
Returns:
the intersection of those two lists
Throws:
java.lang.NullPointerException - if either list is null
2.static java.util.List	removeAll(java.util.Collection collection, java.util.Collection remove) 
          Removes the elements in remove from collection.
public static java.util.List removeAll(java.util.Collection collection,
                                       java.util.Collection remove)
Removes the elements in remove from collection. That is, this method returns a list containing all the elements in c that are not in remove
Parameters:
collection - the collection from which items are removed (in the returned collection)
remove - the items to be removed from the returned collection
Returns:
a List containing all the elements of c except any elements that also occur in remove.
Throws:
java.lang.NullPointerException - if either parameter is null
3.static java.util.List	subtract(java.util.List list1, java.util.List list2) 
          Subtracts all elements in the second list from the first list, placing the results in a new list.
subtract

public static java.util.List subtract(java.util.List list1,
                                      java.util.List list2)
Subtracts all elements in the second list from the first list, placing the results in a new list.
This differs from List.removeAll(Collection) in that cardinality is respected; if list1 contains two occurrences of null and list2 only contains one occurrence, then the returned list will still contain one occurrence.

Parameters:
list1 - the list to subtract from
list2 - the list to subtract
Returns:
a new list containing the results
Throws:
java.lang.NullPointerException - if either list is null
4.static java.util.List	sum(java.util.List list1, java.util.List list2) 
          Returns the sum of the given lists.
sum

public static java.util.List sum(java.util.List list1,
                                 java.util.List list2)
Returns the sum of the given lists. This is their intersection subtracted from their union.
Parameters:
list1 - the first list
list2 - the second list
Returns:
a new list containing the sum of those lists
Throws:
java.lang.NullPointerException - if either list is null

5.static java.util.List	union(java.util.List list1, java.util.List list2) 
          Returns a new list containing the second list appended to the first list.
public static java.util.List union(java.util.List list1,
                                   java.util.List list2)
Returns a new list containing the second list appended to the first list. The List.addAll(Collection) operation is used to append the two given lists into a new list.
Parameters:
list1 - the first list
list2 - the second list
Returns:
a new list containing the union of those lists
Throws:
java.lang.NullPointerException - if either list is null
6.static boolean	isEqualList(java.util.Collection list1, java.util.Collection list2) 
          Tests two lists for value-equality as per the equality contract in List.equals(java.lang.Object).
public static boolean isEqualList(java.util.Collection list1,
                                  java.util.Collection list2)
Tests two lists for value-equality as per the equality contract in List.equals(java.lang.Object).
This method is useful for implementing List when you cannot extend AbstractList. The method takes Collection instances to enable other collection types to use the List implementation algorithm.
Note: The behaviour of this method is undefined if the lists are modified during the equals comparison.
Parameters:
list1 - the first list, may be null
list2 - the second list, may be null
Returns:
whether the lists are equal by value comparison