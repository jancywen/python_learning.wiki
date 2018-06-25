np.ceil()取整，不改变数据类型

    a = np.array([-1.7, -1.5, -0.2, 0.2, 1.5, 1.7, 2.0])
    print(np.ceil(a))
    print(type(np.ceil(a)[0]))

    [-1. -1. -0.  1.  2.  2.  2.]
    <class 'numpy.float64'>