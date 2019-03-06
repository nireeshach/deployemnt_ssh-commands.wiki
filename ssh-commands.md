Welcome to the deployemnt_ssh-commands wiki!

to login into dev machine

ssh -i ~/.ssh/id_rsa.pub nireesha@35.196.140.93

amazonreviews: gunicorn -b 0.0.0.0:9000 main:app --workers=1 --timeout 720 --daemon

automated: gunicorn -b 0.0.0.0:9000 main:app --workers=1 --timeout 720 --daemon

to kill the running urls

pkill -f "gunicorn -b 0.0.0.0:9000"
pgrep -f "gunicorn -b 0.0.0.0:9000"

(or)
pkill -f "gunicorn -b 0.0.0.0:8080"
pgrep -f "gunicorn -b 0.0.0.0:8080"