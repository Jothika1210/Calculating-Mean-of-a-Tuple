# Calculating-Mean-of-a-Tuple


tpl=eval(input("enter tuple:"))
length=len(tpl)
mean=sum=0
for i in range(0,length):
    sum+=tpl[i]
    mean=sum/length
    print("given tuple is:",tpl)
    print("the mean of given tuple is:",mean)

OUTPUT

enter tuple:(2,4,6,8)
given tuple is: (2, 4, 6, 8)
the mean of given tuple is: 0.5
given tuple is: (2, 4, 6, 8)
the mean of given tuple is: 1.5
given tuple is: (2, 4, 6, 8)
the mean of given tuple is: 3.0
given tuple is: (2, 4, 6, 8)
the mean of given tuple is: 5.0



