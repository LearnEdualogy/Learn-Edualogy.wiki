# 1. Clone your wiki repository
git clone https://github.com/LearnEdualogy/Learn-Edualogy.wiki.git

# 2. Go inside the wiki folder
cd Learn-Edualogy.wiki

# 3. Create a new footer file
echo "---" > _Footer.md
echo "© 2025 Learn Edualogy | All Rights Reserved" >> _Footer.md
echo "" >> _Footer.md
echo "📚 **Quick Links**" >> _Footer.md
echo "- [🏠 Home](Home)" >> _Footer.md
echo "- [📝 About](About)" >> _Footer.md
echo "- [📊 Quizzes](Quizzes)" >> _Footer.md
echo "- [📩 Contact](Contact)" >> _Footer.md
echo "" >> _Footer.md
echo "✨ **Follow Us**" >> _Footer.md
echo "[YouTube](https://www.youtube.com/@LearnEdualogy) | [Instagram](https://www.instagram.com/learnedualogy) | [Facebook](https://www.facebook.com/learnedualogy) | [Pinterest](https://in.pinterest.com/learnedualogy)" >> _Footer.md

# 4. Stage the file
git add _Footer.md

# 5. Commit the changes
git commit -m "Added custom footer to wiki"

# 6. Push to GitHub
git push
