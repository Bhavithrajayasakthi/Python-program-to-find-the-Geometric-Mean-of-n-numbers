# Python-program-to-find-the-Geometric-Mean-of-n-numbers
def geometric_mean():
    count = int(input("Enter the number of values: "))
    p = 1.0
    c = 0

    while c < count:
        x = float(input("Enter a real number: "))
        p = p * x
        c = c + 1

    gm = p ** (1.0 / count)
    print("The geometric mean is:", gm)

geometric_mean()
output :

Enter the number of values: 3
Enter a real number: 2
Enter a real number: 4
Enter a real number: 8
output:

The geometric mean is: 4.0
