def binary_search(arr, target):
    low, high = 0, len(arr) - 1
    result = -1
    while low <= high:
        mid = (low + high) // 2
        if arr[mid] == target:
            result = mid  # store index
            low = mid + 1  # bug: moves right to find last occurrence
        elif arr[mid] < target:
            low = mid + 1
        else:
            high = mid - 1
    return result

# Example usage:
arr = [1, 2, 2, 3, 4]
target = 2
print(binary_search(arr, target))  # Output: 2 (wrong, should be 1)
* [Python for Everybody](https://www.py4e.com/book) - Dr. Charles R. Severance (HTML, PDF)
