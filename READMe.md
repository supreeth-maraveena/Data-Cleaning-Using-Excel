**Excel Data Cleaning & Formatting Guide**

**STEP 1: Formatting the Cells**

1.  Select any cell → Press **Ctrl + A** (to select the entire table)
    
2.  Go to **Home** tab → **Format** (in the Cells group)
    
3.  Click the dropdown and choose:
    
    *   **AutoFit Row Height**
        
    *   **AutoFit Column Width**
        

**Shortcuts:**

*   AutoFit Column Width → **Alt + H + O + I**
    
*   AutoFit Row Height → **Alt + H + O + A**
    

**STEP 2: Finding & Replacing Info**_(Used to remove unwanted text like content inside brackets)_

1.  Select the required column
    
2.  Press **Ctrl + H** (Find & Replace dialog)
    
3.  In **Find what:** type the pattern (e.g., ( \* ))
    
4.  Leave **Replace with:** empty
    
5.  Click **Replace All**
    

⚠️ **Warning:** If no column is selected, it will affect the entire sheet.

**STEP 3: Convert to Lowercase / Uppercase**

1.  Insert a new column
    
    *   Shortcut: **Ctrl + Shift + +**
        
2.  In the first cell of the new column, enter the formula:
    
    *   \=LOWER(range) or =UPPER(range)
        
3.  Copy the entire column (**Ctrl + C**)
    
4.  Paste as **Values** only
    
5.  Delete the old column (**Ctrl + -**)
    

⚠️ **Important:** Always paste as values before deleting the original column, otherwise the formula column will also get deleted.

**STEP 4: TRIM and PROPER**

*   **TRIM** → Removes extra spaces
    
*   **PROPER** → Capitalizes the first letter of each word
    

**Steps:**

1.  Create a new column
    
2.  Enter the formula:=TRIM(PROPER(range))
    
3.  Copy the column (**Ctrl + C**)
    
4.  Paste as **Values**
    
5.  Delete the old column
    

**STEP 5: Splitting Data into Columns (Text to Columns)**

1.  Create new columns if needed (for the split data)
    
2.  Select the column you want to split
    
3.  Go to **Data** tab → **Text to Columns**
    
4.  Choose **Delimited** → Click **Next**
    
5.  Select the delimiter (comma, space, tab, etc.)
    
6.  Click **Finish**
    

**STEP 6: Remove Duplicates**

1.  Select the entire table
    
2.  Go to **Data** tab
    
3.  Click **Remove Duplicates**
    
4.  Select the columns you want to check for duplicates
    
5.  Click **OK**
    

**STEP 7: Filling Empty Cells**

1.  Select the entire table
    
2.  Go to **Home** → **Find & Select** → **Go To Special** → **Blanks**
    
3.  Type the value you want to fill (e.g., **NA** / **Unknown** / **NaN**)
    
4.  Press **Ctrl + Enter**
    

⚠️ **Warning:** Without pressing **Ctrl + Enter**, only the active cell will be filled.

**STEP 8: Handling Errors**_(For errors like #DIV/0!, #VALUE!, etc.)_

1.  Select the first cell with the formula
    
2.  Replace the formula with:=IFERROR(original\_formula, "NA")Example: Change =I3/H3 to =IFERROR(I3/H3, "NA")
    
3.  Press **Enter**
    
4.  Drag the fill handle or double-click to apply to the entire column
    

**STEP 9: Formatting Headers**

1.  Select the header row
    
    *   Shortcut: **Ctrl + Shift + →** (right arrow)
        
2.  Apply desired formatting:
    
    *   **Bold**
        
    *   Change font style/size
        
    *   Apply cell background color
        

**STEP 10: Remove Gridlines (Optional)**

1.  Go to **View** tab
    
2.  Uncheck **Gridlines**
    

**Shortcut:Alt + W + V + G**



**Final Summary (Quick Reference)**

1.  AutoFit cells
    
2.  Clean text (Find & Replace)
    
3.  Change case (LOWER / UPPER)
    
4.  Fix spacing & names (TRIM + PROPER)
    
5.  Split columns (Text to Columns)
    
6.  Remove duplicates
    
7.  Fill blank cells
    
8.  Handle errors (IFERROR)
    
9.  Format headers
    
10.  Remove gridlines (optional)