# **bioinfo_gui_scripts**  
python scripts that can be easily transformed to gui programs for wet lab scientists to use  
# **depedences:**  
1. python3
2. anaconda/miniconda
3. biopython: `conda install biopython`  
4. Gooey: `conda install -c conda-forge gooey`      
5. Pandas: `conda install -c anaconda pandas`
# **example usage**  
to trasform any of the scripts to gui the only thing to do is to run: `python my_favorite_script.py` and a gui screen will pop up for you to use!!  
# **example GUI**  
![](https://github.com/olgatsiouri1996/bioinfo_gui_scripts/blob/master/gui_example.png)  
# **Extra notes for unix users**  
I recommend creating aliases for the python scripts. To do this:  
1. Open the bash_aliases file: `nano ~/.bash_aliases`  
2. Type `alias my_favorite_script='python3 /path/to/my_favorite_script.py'`  
3. close the file with Ctrl + X and type: `source ~/.bash_aliases`   
4. Finally type `my_favorite_script -h` to see how it works. If you want to run those scripts as a part of a  bash pipeline you can run the bash script 
   interactively for example:     `bash -i pipeline.sh` 