# 👋 Welcome to the shared_memory wiki 🧾!


here is the list of available functions shared across different languages. Python, Julia, Matlab have the same naming but Wolfram Language (Mathematica) does not support underscore in naming which is mentioned specificly.

## 1️⃣ Initilization
1. set_shared_memory_path (setup the shared memory file on disk to store the address)
2. set_shared_memory_data (set the data stored in the memory)


## ♻ Manipulation
3. set_shared_memory_dimensions (change stored data dimensions, limited)

## 📥 Recieve Information
5. get_shared_memory_rank (get data rank)
6. get_shared_memory_flatten_length (get data flatten length)
7. get_shared_memory_data_type (get data type)
8. get_shared_memory_dimensions (get data dimensions)
9. get_shared_memory_flatten_data (get data in flatten form)
10. get_shared_memory_data (get data in the same dimensions shared)

## 🗑️ Finalization
11. delete_shared_memory (delete the shared memory and file used for that)
