To push any changed code to GitHub, this (in Terminal) should work:

cd ~/Documents/bobagoround/  
git pull origin main  
git add .  
git commit -m "SHORT DESCRIPTION OF WHAT CHANGED"  
git branch -M main  
git push -u origin main