Numpy Tutorial:
**(1) arange, linspace and Slicing**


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

d = np.arange(start=10, stop=20, step=2, dtype=np.float32)
print(d)
[10. 12. 14. 16. 18.]
c = np.array((4, 5, 6), dtype=np.float32)
d = np.linspace(start=10, stop=13, num=3) --> [10.  11.5 13. ]
f = 10*c  
# Multiply a matrix with scalar. The matrix e is of dtype=int64 but the final matrix is of dtype=float64
print(f, f.dtype) --> [40. 50. 60.] float32

k = f > 50
print(k) --> [False False  True]
print(f[k]) # Returns values in p that are True in t
print(f[f>50]) # This is same as the previous line except that we are not creating a new array t -->[60.]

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

ravel_a = a.ravel() # Convert to 1D vector
print(ravel_a)

(3) Array Manipulation: .sort .astype .random.rand  .nonzero
a = np.random.rand(2, 4)
a.sort()
print(a)
[[0.44738968 0.45981662 0.64227688 0.85315823]
 [0.25980225 0.29669146 0.38513613 0.48263177]]


a = np.random.rand(2, 4)*2
a = a.astype(np.int)
print(a, a.dtype)
print(a.nonzero()) ## Returns  tuple_of_arrays : tuple Indices of elements that are non-zero.

[[1 0 1 0]
 [1 1 0 1]] int64
(array([0, 0, 1, 1, 1]), array([0, 2, 0, 1, 3]))


a = np.random.rand(2, 2)*5
b = a.astype('int')
print(b)
print('Any element is {0}'.format(b.any()))
print('Sum of all elements is {0}'.format(b.sum()))
print('The product of all element is {0}'.format(b.prod()))
print('The max of all element is {0}'.format(b.max()))

[[4 1]
 [2 3]]
Any element is True
Sum of all elements is 10
The product of all element is 24
The max of all element is 4


(4) Array Indexing: astype('int')

a = np.random.rand(10, 10)*5
b = a.astype('int')
print(b)
print('The rows=1 and cols=2 element is {0}'.format(b[1,2])) 
print('The first col is {0}'.format(b[:,0])) # rows, cols. all rows for cols=0
print('The third row is {0}'.format(b[2, :])) # all cols for rows = 2

Convert any object to a ndarray. If copy is set to True, then a new copy is made.
# Convert a Python list or tuple to numpy array
import numpy as np

c = np.array((4, 5, 6), dtype=np.int32) # Change this to int and see the output
print(c, type(c), c.dtype)



(5) zeros, ones, identity
d = np.zeros(shape=(3, 4), dtype=np.int64)
e = np.ones(shape=(3, 3), dtype=np.int32)
f = np.identity(n=3, dtype=np.int32)

(6) A power ball needs a list of 6 numbers. The first 5 numbers have value between 1 and 59.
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



(7) Deep Vs Shallow Copy: 

d = a
a[0][0] = 4
print(a)
print(d) # Shallow Note d and a will have same values even though we modified only a
d = a.copy()
a[0][0] = 3
print(a)
print(d) # Note d and a will have different values


(8) Calculate Pi 

noofterms = 100

# Create numerator array
numerator = np.ones(shape=(1, noofterms))
print("numerator is: {0} ".format(numerator))
# Change alternate values from +1 to -1
numerator = np.empty((noofterms,),int)
numerator[::2]=1
numerator[1::2] = -1
#numerator[0, 1::2] = -1
print("numerator is: {0} ".format(numerator))
# Denominator = 1, 3, 5, 7 ...

# Sum all terms and multiply by 4
denominator = np.linspace(1, noofterms*2-1, noofterms)
print('denominator is: ', denominator)
pival = 4.0*np.sum(numerator/denominator)
print('The value of pi is {0}'.format(pival))
