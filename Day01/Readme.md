# 1 linearsearch
-  search linear simple algorithm to find a target number in a list
- this is started from left elment to right elment
- if the target number is found in the list then it will print "Target number found in the list."
or can print the index of the target number in the list
- if the target number is not found in the list then it will print "Target number not found in the list."

example:
list1=[1,2,3,4,5]       
target=int(input("Enter the target number: "))
for i in list1:
    if i==target:
        print("Target number found in the list.")
        break
else:
    print("Target number not found in the list.")
you can make a function for linear search 
def linear_search(list1, target):
    for i in list1:
        if i == target:
            return "Target number found in the list."
    
    return "Target number not found in the list."
# 2 binary search
- binary search it is faster than linear search but it only works on sorted list
- binary search it is starter detrmined the first elmint and last - - elmint of the list addntion to detrmine the middle elment of list  
 - if the middle elment is equal to target number then it will print - "Target number found in the list."
- if the middle elment is less than target number no move the group of list more than middle elment 
# الاشياء الاخري التي تعلمتها
- تعلمت كيف اقوم بالبحث عن رقم في قائمة باستخدام خوارزمية البحث الثنائي
- تعلمت كيف اقوم بتحديد بداية ونهاية القائمة واستخدامها في البحث
- تعلمت كيف اقوم بتحديد منتصف القائمة واستخدامه في البحث
تعلمت أنواع خوارزميات البحث المختلفة مثل البحث الخطي والبحث الثنائي
# Type of Sort algorithms
- 1 bubble sort
-1 insertion sort
بالتفاصيل الخاصه بهم

والانواع الاخري ولكن ليس بتفاصيلهم 
 1 selection sort
2 merge sort
3 quick sort
# Soft skills
1 - فهم وتلخيص مهارة 
Stay with hard problems and don't give up until you solve it.
