# Matrices
Requires the vectors.py library.

***

## Functions

##Constructor
    A = Matrix((1, 2, 3), (5, 6, 6), (7, 8, 9))

### reset()
Set the matrix to the identity matrix (if it's square)

### transpose(other)
Returns a matrix with the rows and columns swapped.

### row_num()
Returns the number of rows in the matrix

### col_num()
Returns the number of columns in the matrix

### get_element(row, column)
Returns the element of the matrix at coordinate (row, column)

### set_element(row, column)
Sets the element of the matrix at coordinate (row, column)

### scale(const)
Returns a version of the matrix scaled by const

    A = Matrix((1, 2), (3, 4))

    A.scale(3)
    # OR
    A * 3

    >>>[3 6
    >>> 9 12]

### add(B)
Returns A with B (another matrix) added to it

    A = Matrix((1, 2), (3, 4))
    B = Matrix((2, 3), (4, 5))

    A.add(B)
    # OR
    A + B

    >>>[3 5
    >>> 7 9]

### subtract(B)
Returns A with B (another matrix) added to it

    A = Matrix((1, 2), (3, 4))
    B = Matrix((2, 3), (4, 5))

    A.subtract(B)
    # OR
    A - B

    >>>[-1 -1
    >>> -1 -1]

### multiply(B)
Returns matrix A multiplied by matrix B

    A = Matrix((1, 2), (3, 4))
    B = Matrix((2, 3), (4, 5))

    A.multiply(B)
    # OR
    A * B

    >>>[10 13
    >>> 22 29]

### determinant()
Returns the determinant of any square matrix

    A = Matrix((1, 2, 3), (2, 3, 4), (5, 6, 7))

    A.determinant()

    >>>0

### matrix_exclude(row=None, col=None)
Returns a copy of the matrix with any given row or column excluded

    A = Matrix((1, 2, 3), (2, 3, 4), (5, 6, 7))

    A.matrix_exclude(0, 0)

    >>>[3 4
        6 7]

### remove_row(i)
Removes row i from given matrix

### remove_col(i)
removes column i from given matrix

### invert()
Return a copy the matrix inverted (must be square and determinant but not equal 0)
That is, a matrix such that A multiplied by it's inverse gives the identity matrix

### echelon()
Uses Gaussian elimination to put matrix in echelon form

### rref()
Uses Gaussian elimination to put matrix in row reduced echelon form

## Elementary row operations
### row_add(i, j, scale=1)
Adds row i (scaled by scale) to row j

### row_scale(i, const)
Scales row i by const

### row_switch(i, j)
Switches row i with row j