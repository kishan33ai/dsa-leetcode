class Solution:
    def isAnagram(self, s: str, t: str) -> bool:
        if len(s) != len(t):      # check both string's length is equal or not
            return False          # here return false if not equal length

        countS, countT = {}, {}    # dictionaries for store & count letters of S and T

        for i in range(len(s)):
            countS[s[i]] = 1 + countS.get(s[i], 0)     # check the value in dictionary countS are already or not -- if there is already then return how much already like 1 or 2 or 3  after checking and counting Plus with 1 -- if not already the retrun 0 plus with 1 so became 1
            countT[t[i]] = 1 + countT.get(t[i], 0)      # same as countS

        return countS == countT      # after storing value in dictionary -- compare length-- why only length ? -- because in dictionary there is only KEY-VALUE ('a':2) -- it's check KEY is same or not -- check it's VALUE(count) are same or not -- it's not checking position --> countS==countT
