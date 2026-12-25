# Norm of a matrix
## Aim
To write a program to find the 1-norm, 2-norm and infinity norm of the matrix and display the result in two decimal places.
## Equipment’s required:
1.	Hardware – PCs
2.	Anaconda – Python 3.7 Installation / Moodle-Code Runner
## Algorithm:
	1. Get the input matrix using np.array()   
    2. Find the 2-norm of the matrix using np.linalg.norm()
	3. Print the norm of the matrix in two decimal places.
## Program:
```Python
# Register No:
# Developed By:
# 1-Norm of a Matrix
import os
os.environ["OPENBLAS_NUM_THREADS"]="1"
import numpy as np
A=np.array(eval(input()))
norm1=np.linalg.norm(A,1)
norm="{:.2f}".format(norm1)
print(norm)



# 2-Norm of a Matrix
import os
os.environ["OPENBLAS_NUM_THREADS"]="1"
import numpy as np
A=np.array(eval(input()))
norm1=np.linalg.norm(A,2)
norm=f"{norm1:.2f}"
print(norm)




# Infinity Norm of a Matrix
import os
os.environ["OPENBLAS_NUM_THREADS"]="1"
import numpy as np
A=np.array(eval(input()))
norm=np.linalg.norm(A,np.inf)
print(norm)




```
## Output:
### 1-Norm of a Matrix
<br>
<br>
<br>
<img width="1293" height="911" alt="image" src="https://github.com/user-attachments/assets/11420f24-1f61-4d7f-af95-8a82073928eb" />

### 2-Norm of a Matrix
<br>
<br>
<br>
<img width="1163" height="857" alt="image" src="https://github.com/user-attachments/assets/443666c8-2d49-4cbf-907e-9cd8e4d33e14" />

### Infinity Norm of a Matrix
<br>
<br>
<br>
<img width="1236" height="893" alt="image" src="https://github.com/user-attachments/assets/654d4600-a2e6-4905-9b0c-42538205cade" />

## Result
Thus the program for 1-norm, 2-norm and Infinity norm of a matrix are written and verified.
