# HexSoftwares_Facial_Recognition
import cv2 # type: ignore
import csv
from datetime import datetime
import os

# Create CSV if not exists
if not os.path.exists('Attendance.csv'):
    with open('Attendance.csv', 'w', newline='') as f:
        writer = csv.writer(f)
        writer.writerow(["Name", "Time"])

cap = cv2.VideoCapture(0)

face_cascade = cv2.CascadeClassifier(
    cv2.data.haarcascades + 'haarcascade_frontalface_default.xml'
)

marked_names = set()   # store names already marked

while True:
    ret, frame = cap.read()
    gray = cv2.cvtColor(frame, cv2.COLOR_BGR2GRAY)

    faces = face_cascade.detectMultiScale(gray, 1.3, 5)

    for (x, y, w, h) in faces:
        cv2.rectangle(frame, (x, y), (x+w, y+h), (0, 255, 0), 2)

        name = "MOHANA"

        cv2.putText(frame, name, (x, y-10),
                    cv2.FONT_HERSHEY_SIMPLEX, 1, (255,255,255), 2)

        # Mark only once per person
        if name not in marked_names:
            now = datetime.now()
            time = now.strftime('%H:%M:%S')

            with open('Attendance.csv', 'a', newline='') as f:
                writer = csv.writer(f)
                writer.writerow([name, time])

            marked_names.add(name)
            print("Marked:", name, time)

    cv2.imshow('Webcam', frame)

    if cv2.waitKey(1) & 0xFF == 27:
        break

cap.release()
cv2.destroyAllWindows()
