np.random.permutation()
输入一个数或者数组，生成一个随机序列

    >>np.random.permutation([1, 4, 9, 12, 15])
    array([15,  1,  9,  4, 12])

    >>arr = np.arange(9).reshape((3, 3))
    array([[0, 1, 2],
           [3, 4, 5],
           [6, 7, 8]])
    >>np.random.permutation(arr)
    array([[6, 7, 8],
           [0, 1, 2],
           [3, 4, 5]]) 

    >>permutation = list(np.random.permutation(10))
    [5, 1, 7, 6, 8, 9, 4, 0, 2, 3]
    >>Y = np.array([[1,1,1,1,0,0,0,0,0,0]])
    >>Y_new = Y[:, permutation]
    array([[0, 1, 0, 0, 0, 0, 0, 1, 1, 1]])

设置 seed 以确保每次运行时结果都一样

    np.random.seed(42)