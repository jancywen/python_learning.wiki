meshgrid的作用是根据传入的两个一维数组参数生成两个数组元素的列表。如果第一个参数是xarray，维度是xdimesion，第二个参数是yarray，维度是ydimesion。那么生成的第一个二维数组是以xarray为行，ydimesion行的向量；而第二个二维数组是以yarray的转置为列，xdimesion列的向量。

    xnums = np.arange(4)
    ynums = np.arange(5)
    print('xnums:\n', xnums)
    print('ynums:\n', ynums)

    data_list = np.meshgrid(xnums, ynums)
    print('data_list:\n', data_list)

    x, y = data_list
    print('x.shape:', x.shape)
    print('y.shape:', y.shape)

    xnums:
     [0 1 2 3]
    ynums:
     [0 1 2 3 4]
    data_list:
     [array([[0, 1, 2, 3],
           [0, 1, 2, 3],
           [0, 1, 2, 3],
           [0, 1, 2, 3],
           [0, 1, 2, 3]]), array([[0, 0, 0, 0],
           [1, 1, 1, 1],
           [2, 2, 2, 2],
           [3, 3, 3, 3],
           [4, 4, 4, 4]])]
    x.shape: (5, 4)
    y.shape: (5, 4)
