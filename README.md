# firstUniqchar
def firstUniqchar(s):     d={}     for i in range(len(S)):         if s[i] in d:             d[s[i]]+=1         else:             d[s[i]]=1     for key,value in d.iteams():         if value==1:             return s.index(key)     return-1 s=input("Enter the String : ") print(firstUniqchar(s))
