# 👋 Welcome to the shared_memory wiki 🧾!


here is the list of available functions shared across different languages. Python, Julia, and Matlab have the same naming but Wolfram Language (Mathematica) follows PascalCase naming due to language limitation and Java due to convention follows camelCase naming.

## 1️⃣ Initialization
1. [set_shared_memory_path](https://github.com/ben-izd/shared_memory/wiki/set_shared_memory_path) (setup the shared memory file on disk to store the address)
2. [set_shared_memory_data](https://github.com/ben-izd/shared_memory/wiki/set_shared_memory_data) (set the data stored in the memory)


## ♻ Manipulation
3. [set_shared_memory_dimensions](https://github.com/ben-izd/shared_memory/wiki/set_shared_memory_dimensions) (change stored data dimensions, limited)

## 📥 Recieve Information
5. [get_shared_memory_rank](https://github.com/ben-izd/shared_memory/wiki/get_shared_memory_rank) (get data rank)
6. [get_shared_memory_flatten_length](https://github.com/ben-izd/shared_memory/wiki/get_shared_memory_flatten_length) (get the data's flatten length)
7. [get_shared_memory_data_type](https://github.com/ben-izd/shared_memory/wiki/get_shared_memory_data_type) (get data type)
8. [get_shared_memory_dimensions](https://github.com/ben-izd/shared_memory/wiki/get_shared_memory_dimensions) (get data dimensions)
9. [get_shared_memory_flatten_data](https://github.com/ben-izd/shared_memory/wiki/get_shared_memory_flatten_data) (get data in flattened form)
10. [get_shared_memory_data](https://github.com/ben-izd/shared_memory/wiki/get_shared_memory_data) (get data in the same dimensions shared)

## 🗑️ Finalization
11. [delete_shared_memory](https://github.com/ben-izd/shared_memory/wiki/delete_shared_memory) (If possible unload the data stored in the memory, otherwise delete the file used for accessing)
