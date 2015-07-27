# Matrices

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
Return a version of the matrix scaled by const

    