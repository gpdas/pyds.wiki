# Linked Lists

# Coding Exercises:
1. Extend the singly linked list class created in the previous tutorial with two new methods


<details>
  <summary>insert(element, index)</summary>

```python
    def insert(self, element, index):
        """insert element at a given index
        """
        if index < 0 or index > self._size:
            raise Exception("Index out of range")

        if index == 0:
            # as first node
            new_node = self._Node(element)
            new_node._next = self._head
            self._nodes.append(new_node)
            self._head = new_node
            self._size += 1
        else:
            # in between two nodes
            node = self._head
            for i in range(index-1):
                node = node._next
            next_node = node._next
            new_node = self._Node(element)
            node._next = new_node
            new_node._next = next_node
            self._nodes.append(new_node)
            self._size += 1       
```
</details>

<details>
  <summary>remove(element)</summary>

```python
    def remove(self, element):
        """remove a given element from the linked list"""
        if self._size == 0:
            raise Exception("No elements in the linked list")

        node = self._head
        element_found = False
        if node._element == element:
            temp_node = node
            self._head = self._head._next
            element_found = True
        else:
            for i in range(self._size-1):
                prev_node = node
                node = node._next
                if node._element == element:
                    temp_node = node
                    prev_node._next = node._next
                    element_found = True
                    break
        if element_found:
            # removed node is still in the list of nodes, remove it
            self._nodes.remove(temp_node)
            self._size -= 1
            return True
        else:
            print ("Element not found in the linked list")
            return False
```
</details>

2. Extend the doubly linked list class created in the previous tutorial with two new methods
<details>
  <summary>insert (element, index)</summary>

```python
    def insert(self, element, index):
        """insert and element at a given index
        """
        if index < 0 or index > self._size:
            raise Exception("index out of range")

        if index <= self._size / 2:
            # first half
            prev_node = self._header
            for i in range(index):
                prev_node = prev_node._next
        else:
            # second half
            prev_node = self._trailer
            for i in range(self._size - index + 1):
                prev_node = prev_node._prev

        next_node = prev_node._next
        new_node = self._Node(element)
        new_node._next = next_node
        next_node._prev = new_node
        new_node._prev = prev_node
        prev_node._next = new_node

        self._nodes.append(new_node)
        self._size += 1
```
</details>

<details>
  <summary>remove(element)</summary>

```python
    def remove(self, element):
        """remove a given element from the linked list"""
        if self._size == 0:
            raise Exception("No elements in the linked list")

        element_found = False
        curr_node = self._header
        for i in range(self._size-1):
            curr_node = curr_node._next
            if curr_node._element == element:
                element_found = True
                break

        if element_found:
            prev_node = curr_node._prev
            next_node = curr_node._next
            prev_node._next = next_node
            next_node._prev = prev_node
            # unlinked node is still in the list of nodes, remove it
            self._nodes.remove(curr_node)
            self._size -= 1
            return True
        else:
            print ("Element not found in the linked list")
            return False
```
</details>

3. Using the concepts of singly linked list, create a queue class with a header sentinel, and two methods for `push` and `pop`. 

<details>
  <summary>SinglyLinkedQueue</summary>

```python
class SinglyLinkedQueue(object):
    """queue (FIFO) using a singly linked list with a header sentinel
    """
    class _Node(object):
        """an internal node class
        """
        __slot__ = "_element", "_next"

        def __init__(self, element):
            self._element = element
            self._next = None

    def __init__(self):
        """create singly linked queue object
        """
        self._header = self._Node(None)
        self._size = 0
        self._nodes = []

    def __len__(self):
        """return length of the linked list object
        """
        return self._size

    def is_empty(self):
        """return True if the linked list object is empty
        """
        return self._size == 0

    def __repr__(self):
        """return the string representation of the linked list object
        """
        items = []
        node = self._header
        for i in range(self._size):
            node = node._next
            print (node)
            items.append(node._element)
        return str(items)

    def push(self, element):
        """push an element
        """
        # complete this method
        pass

    def pop(self):
        """pop an element
        """
        # complete this method
        pass

if __name__ == "__main__":
    my_queue = SinglyLinkedQueue()
    print("len(my_queue) = ", len(my_queue))
    print("my_queue = ", repr(my_queue))
    print("my_queue.is_empty() ? = ", my_queue.is_empty())
```
</details>


