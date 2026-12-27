# Module 1 assignment

**Question:** How big was the flood that Hurricane Helene caused on the New River, and could someone else repeat your answer?

Work through the parts in order. **Do not use AI.** Type the code and commands yourself.

Problems are normal in this module, because every computer is different. If you are stuck for more than 15 minutes, write down the exact error message and ask a classmate or your instructor.

## Part A. Set up Git and GitHub (January 19)

1. In RStudio, open the **Terminal** tab (next to the **Console** tab), type `git --version` and press Enter. If you see a version number, Git is installed. If not, install it for your computer:

    - **Windows:** You will see a message that `git` is not recognized or not found. Download [Git for Windows](https://git-scm.com/downloads/win), run the installer and keep the default choices. Then close RStudio, open it again and repeat the command.
    - **Mac:** If a window asks to install the command line developer tools, click **Install**. This can take 10 minutes or more. When it finishes, restart RStudio and repeat the command.

    If it still does not work, see [Install Git](https://happygitwithr.com/install-git.html).

2. In the **Console**, install the packages for this module, even if you already have them. This way we all work from the same, current versions:

   ```r
   install.packages(c("tidyverse", "usethis", "gitcreds"))
   ```

   If R asks whether to restart, click **Yes**. If it asks whether to install from source, type `no` and press Enter.

3. Tell Git who you are. Use your own GitHub username, and the email address on your GitHub account:

   ```r
   usethis::use_git_config(user.name = "your-username", user.email = "you@example.org")
   ```

4. Create a token. This is a password that lets RStudio talk to GitHub:

   ```r
   usethis::create_github_token()
   ```

   A web page opens. Set the token to expire **after May 15, 2027**, then create it. Copy it and save it in a password manager. Never put it in a file in your project.

5. Give the token to RStudio. Paste it when you are asked:

   ```r
   gitcreds::gitcreds_set()
   ```

   To paste, press **Ctrl+V** on Windows or **Cmd+V** on a Mac, then press Enter.

6. Turn off automatic code suggestions. In RStudio, open **Tools > Global Options** and turn off code suggestions from any AI assistant. While you are there, open **General**, uncheck "Restore .RData" and set "Save workspace on exit" to **Never**.

## Part B. Start the project (January 21)

7. Open the template link on Canvas. Click **Use this template > Create a new repository**. Make yourself the owner, name it `setup-` followed by your username, and choose **Private**.

8. Give your instructor access. In your new repository, open **Settings > Collaborators > Add people** and add the username "rqthomas".

9. Click the green **Code** button and copy the HTTPS link.

10. In RStudio, choose **File > New Project > Version Control > Git**. Paste the link and choose a folder for this course. Avoid folders that sync to the cloud, such as OneDrive or iCloud. They can cause problems with Git. On many Windows computers, **Documents** and **Desktop** sync to OneDrive, so make a folder such as `C:\Users\your-name\courses` instead. On a Mac, these two folders may sync to iCloud, so make a folder in your home folder.

## Part C. Make the document

11. Choose **File > New File > Quarto Document**. Use the title "Module 1: Setup" and your name. Save it as `setup.qmd` in the **`assignment`** folder.

12. Switch from **Visual** to **Source**, above the document. Change the top so that it looks like this:

    ```yaml
    ---
    title: "Module 1: Setup"
    author: "Your name"
    format:
      typst:
        fig-format: png
    ---
    ```

    `typst` makes a PDF, and you do not need to install anything else. `fig-format: png` sets the image type for plots and prevents an error on some Macs. Spaces matter here.

13. Delete the example text. Add the link to your GitHub repository. Then add this code chunk:

    ````
    ```{r}
    #| message: false
    library(tidyverse)
    river <- read_csv("data/new_river_2024.csv")
    ```
    ````

    The path starts from the folder that holds `setup.qmd`. It does not start with `/Users` or `C:`, so it works on any computer.



14. Click **Render**. When it works, open the **Git** tab, check the box beside `setup.qmd`, and click **Commit**. Write a message that says what you did, such as "Read in river flow data." This is commit 1.

15. Add a chunk that plots the flow:

    ````
    ```{r}
    ggplot(river, aes(x = date, y = flow_cfs)) +
      geom_line() +
      labs(x = "Date", y = "Flow (cubic feet per second)")
    ```
    ````

16. Add a chunk that finds the days with the highest flow. Read the help page first by typing `?slice_max` in the Console. Look at the **Examples** at the bottom.

    ````
    ```{r}
    river |>
      slice_max(flow_cfs, n = 3)
    ```
    ````

17. Answer these questions in your document:

    - **Question 1.** On which day was the flow highest, and how high was it?
    - **Question 2.** The median flow in 2024 was 3,080 cubic feet per second. About how many times larger was the flood?
    - **Question 3.** What does `n = 3` do in `slice_max()`? Change it, run the code, and describe what happens.

18. Render, then commit again. This is commit 2.

19. Complete `assignment/data/README.md`. The data are from the [U.S. Geological Survey, site 03171000](https://waterdata.usgs.gov/monitoring-location/USGS-03171000/). Read the USGS page on [copyrights and credits](https://www.usgs.gov/information-policies-and-instructions/copyrights-and-credits) to find out who may use them.

20. Click **Push**. Open your repository on GitHub and confirm that your work is there.

## Part D. Could someone else repeat it?

21. On your GitHub page, click **Code > Download ZIP**. Send the file to your partner, and get theirs.

22. Unzip your partner's file:

    - **Windows:** Right-click it and choose **Extract All**. Do not just double-click it. Opening files without extracting them causes errors.
    - **Mac:** Double-click it.

    Then, in the unzipped folder, open `setup.Rproj` (Windows may show it as `setup`, with an RStudio project icon), open `assignment/setup.qmd` and click **Render**. Do not change anything.

23. Add the answer to your own document:

    - **Question 4.** Did your document run on your partner's computer? What was the problem, or what did you do that made it work? What would a stranger still need to know?

24. Add the answer to your own document:

    - **Question 5.** Imagine that your data file also held the names and home addresses of people whose houses flooded, and that your repository were public. What is the ethical problem? Who could be harmed? Name one thing you would change before you shared it. Answer in 50 to 80 words.

25. Fix any problems. Render, commit **both** `setup.qmd` and `setup.pdf`, and push. This is commit 3.

26. Upload `setup.pdf` to Canvas. Then open your submission on Canvas and check that the text and the plot appear and nothing is cut off.

## Help I received

At the end of your document, list the classmates who helped you and any websites that you used.
