# mypro

import time

seconds = int(input("ثانیه: "))

while seconds:
    mins, secs = divmod(seconds, 60)
    print(f"{mins}:{secs}")
    time.sleep(1)
    seconds -= 1

print("تمام شد")
