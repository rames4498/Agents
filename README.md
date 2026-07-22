create virtual env

python -m venv rag_implementation  

now  rag_implementation  is our virtual environment

activate it 

rag_implementation\Scripts\activate 

then install 

 pip install notebook ipykernel   

creating and installing kernel 
here i named my kernel as "rag"

python -m ipykernel install --user --name=rag --display-name "Python (rag)"

verify ur kernel list 

jupyter kernelspec list 


open any ipynb file , select the kernel, if it doesn't showed up

use 

jupyter notebook
