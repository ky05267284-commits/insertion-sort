#insertion sort

import random
import time 
item = [random.randint(1, 100) for _ in range(1000)]
print(item)

start = time.time()

len_item = len(item)

for index in range (1, len_item):

    current = item[index]# store the item in the position index in the variable current 
    index2 = index# store the item position index in the variable index2

    while (index2 > 0 and item[index2-1] > current):

        item[index2] = item[index2-1]
        index2 = index2 - 1

    item[index2] = current
    
end = time.time()

print(item)
print(f"Time taken: {end-start}second for insertion sort ")
