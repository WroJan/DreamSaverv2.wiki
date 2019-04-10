Introduction 
Dream Saver in an android application developed in Kotlin java based programming language. The system is simple but effective, gathers all of users dreams in one place. 

Dreams are saved in SQLite as text format, each dream contain title, description and date. 

Layout
Application has two activities ‘MainActivity’ & ‘AddDreamActivity’. Activity that adds dreams also updates the dreams. 

Main Activity 
Window that welcomes user, linked with activity_main.xml as Recycler view and recycler view uses dream_view.xml as each card in recycler view. 
User can update each dream by pressing on specific card view to update the dream. AddDreamActivity is opened and user can updated the dream by hitting save button. 

Add dream Activity 
Activity where user add dream with Title, Description and the Date. 
Title – Edit Text feature
Description – Text input that expands as text reaches the edge of the screen
Date – plain text displays current date, and has date dialog feature triggered by onClickListener attached to plain text. 
Save button and back arrow shares one onBackPressed() function where alert dialog is implemented. Share button uses android share feature. 
