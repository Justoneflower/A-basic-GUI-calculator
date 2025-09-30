# A-basic-GUI-calculator: A basic yet visually clean GUI calculator that helps the user to carry out simple functions of addition, subtraction, multiplication and division. Thereafter, also allows to clear the input space and keep the window running until closed manually. 

import tkinter as tk

# Functions
def click(button_text):
    entry_field.insert(tk.END, button_text)

def clear():
    entry_field.delete(0, tk.END)

def calculate():
    try:
        result = eval(entry_field.get())
        entry_field.delete(0, tk.END)
        entry_field.insert(tk.END, str(result))
    except:
        entry_field.delete(0, tk.END)
        entry_field.insert(tk.END, "Error")


# Main window
root = tk.Tk()
root.title("Simple GUI Calculator")
root.geometry("300x400")

# Entry field
entry_field = tk.Entry(root, width=16, font=('Arial', 24), bd=4, relief=tk.RIDGE, justify='right')
entry_field.grid(row=0, column=0, columnspan=4)

# Buttons layout
buttons = [
    '7', '8', '9', '/',
    '4', '5', '6', '*',
    '1', '2', '3', '-',
    '0', '.', '=', '+'
]

row_val = 1
col_val = 0

for button_text in buttons:
    action = lambda x=button_text: calculate() if x == '=' else click(x)
    tk.Button(root, text=button_text, width=5, height=2, font=('Arial', 18),
              command=action).grid(row=row_val, column=col_val, padx=5, pady=5)
    col_val += 1
    if col_val > 3:
        col_val = 0
        row_val += 1

# Clear button
tk.Button(root, text='C', width=5, height=2, font=('Arial', 18),
          command=clear).grid(row=row_val, column=0, columnspan=4, sticky="we")

# Run the application
root.mainloop()


<img width="540" height="723" alt="image" src="https://github.com/user-attachments/assets/ed7cced8-3965-4639-bed3-1d68939a2f02" />
