Numpy Tutorial:
**(1) arange and Slicing**


a = np.arange(8) # similar to range(8)

print(a, type(a))

print(a[3], type(a[3])) # since there is only one value, its type is the type of each element
print(a[2:5], type(a[2:5])) # The slicing results in an ndarray

O/P:
[0 1 2 3 4 5 6 7] <class 'numpy.ndarray'>
3 <class 'numpy.int64'>
[2 3 4] <class 'numpy.ndarray'>

b = np.sin(a)
print("Shape is: ", b.shape) # Size of the matrix -> (8,)
print("Number of dimensions are: ", b.ndim) # Number of dimensions -> 1
print("Data type: ", b.dtype) # Data type of each element -> float64
print("Itemsize: ", b.itemsize) # Memory occupied by each element 8
print("type: ", type(b))  # Type of b <class 'numpy.ndarray'>
print("dir: ", dir(b.dtype))
dir:  ['__class__', '__delattr__', '__dir__', '__doc__', '__eq__', '__format__', '__ge__', '__getattribute__', '__getitem__', '__gt__', '__hash__', '__init__', '__init_subclass__', '__le__', '__len__', '__lt__', '__mul__', '__ne__', '__new__', '__reduce__', '__reduce_ex__', '__repr__', '__rmul__', '__setattr__', '__setstate__', '__sizeof__', '__str__', '__subclasshook__', 'alignment', 'base', 'byteorder', 'char', 'descr', 'fields', 'flags', 'hasobject', 'isalignedstruct', 'isbuiltin', 'isnative', 'itemsize', 'kind', 'metadata', 'name', 'names', 'newbyteorder', 'num', 'shape', 'str', 'subdtype', 'type']




(2) Reshape Vs Resize:

a = np.arange(8)
b = a.reshape((2, 4), order='C') # Change the matrix to size 2x4
print(b)

c = a.resize((4, 2))
print(c) # None as resize modifies inplace while reshape creates a new array
print(a)
[[0 1]
 [2 3]
 [4 5]
 [6 7]]




(3) A power ball needs a list of 6 numbers. The first 5 numbers have value between 1 and 59.
The last number also called power ball number will be between 1 and 35. 
Write a Python program to create this list with 6 numbers. Modify the code
so that it is seeded by the current date. 
'''
import time
np.random.seed(int(time.time()))
mainno= 1 + np.random.rand(5,)*58
mainno = mainno.astype(np.int)
powerballno = 1+ np.random.rand(1,)*34
powerballno = powerballno.astype(np.int)
allno = np.concatenate([mainno, powerballno])
print(allno)



(4) Deep Vs Shallow Copy: 

d = a
a[0][0] = 4
print(a)
print(d) # Shallow Note d and a will have same values even though we modified only a
d = a.copy()
a[0][0] = 3
print(a)
print(d) # Note d and a will have different values