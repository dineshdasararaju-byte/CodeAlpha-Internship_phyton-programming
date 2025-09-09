# CodeAlpha-Internship_phyton-programming
import os,shutil def move_images(src,dest):     os.makedirs(dest,exist_ok=True)     [shutil.move(f"{src}/{f}",dest) or print(f"Moved: {f}") for f in os.listdir(src) if f.endswith(".jpg")] move_images("C:/Users/Dinesh/Downloads","C:/Users/Dinesh/Pictures/JPG_Files")
