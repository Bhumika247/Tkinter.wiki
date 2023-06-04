# Tkinter
Tkinter is a Python GUI framework which is built into the Python's Standard Library. We can easily make appealing GUI applications using Tkinter.

## Structure
Typically any usable application interface will have the following structure : 


import tkinter as tk  #importing the Tkinter library

<br>window = tk.Tk()  #creating the main window interface of the application
<br>window.title("app") #naming the application
<br>window.geometry("300x300")#setting the window size

<br>lbl1 = tk.Label(text="Hello") #creating a non-interactive text display
<br>lbl1.pack() #pack() will keep the position of the widget block in the order the widget is packed 

<br>def huhu():  #creating a function for command of button
<br>&nbsp;&nbsp;lbl2 = tk.Label(text="Good Afternoon")  #the label to display when button is clicked
<br>&nbsp;&nbsp;lbl2.pack() #packing the label once button is clicked

<br>btn1 = tk.Button(text="click me",command=huhu)  # creating a button widget
<br>btn1.pack()  #packing the label widget
<br>window.mainloop()  #closing the execution of the main body code


## Widgets

Following are the main widgets that can be used to make an interactive GUI application using Tkinter : 

**Label** : To display a one line non-interactive text
<br>**Button** : To create a button
<br>**Text** : Similar to a Label but to display a text longer than label
<br>**Entry** : To take an User Input
<br>**Frame** : To ogranize the layout of each widget

