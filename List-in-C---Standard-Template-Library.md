参考：https://www.geeksforgeeks.org/list-cpp-stl/

Syntax:
std::list <data-type> name_of_list;

// C++ program to demonstrate the use of list containers
#include <iostream>
#include <list>
using namespace std;
 
int main()
{
    // defining list
    list<int> gqlist{12,45,8,6};
 
    for (auto i : gqlist) {
        cout << i << ' ';
    }
    return 0;
}


.front()      – Returns the value of the first element in the list.
.back()       – Returns the value of the last element in the list.
.push_front() – Adds a new element ‘g’ at the beginning of the list.
.push_back()  – Adds a new element ‘g’ at the end of the list.
.pop_front()  – Removes the first element of the list, and reduces the size of the list by 1.
.pop_back()   – Removes the last element of the list, and reduces the size of the list by 1.
.insert()     – Inserts new elements in the list before the element at a specified position.
.size()       – Returns the number of elements in the list.
.begin()      – begin() function returns an iterator pointing to the first element of the list.
.end()        – end() function returns an iterator pointing to the theoretical last element which follows the last element.
