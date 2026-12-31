class Solution:
    def replaceElements(self, arr: list[int]) -> list[int]:
        MaxOfRight = -1

        for i in range(len(arr)-1, -1, -1):
            newMax = max(MaxOfRight,arr[i])
            arr[i] = MaxOfRight
            MaxOfRight = newMax

        return arr


