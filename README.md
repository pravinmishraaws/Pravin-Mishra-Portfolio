# Portfolio Website (Static HTML/CSS)

A clean, professional **static portfolio website** built with plain HTML and CSS. There is no backend and no database, so it is the ideal project for learning how to host a website — first on a Linux server, then on cloud storage.

It is used as a hands-on project in **DevOps for Beginners: Docker, K8s, AWS & Azure + 4 Projects**, where you deploy it:

- on an **Ubuntu server with Nginx**, reachable at `http://<public-ip>`
- as a static website on **AWS S3**
- as a static website on **Azure Storage**

---

## What is inside

| File | Purpose |
|---|---|
| `index.html` | The portfolio page |
| `style.css` | All styling |
| `images/` | Pictures used on the page |
| `privacy.html`, `terms.html` | Example legal pages |

---

## Run it locally

Open `index.html` in your browser. That is all a static site needs.

---

## Make it yours

Before you deploy, edit the page so it is clearly your deployment. At minimum, change the footer:

```html
<p>Crafted with <span>cloud</span> excellence by Pravin Mishra</p>
```

to something like:

```html
<p><strong>Deployed by:</strong> Your Name | 2026-12-14 | AWS EC2 + Nginx</p>
```

Then replace the name, the "About" text and the links with your own. Keep your proof screenshot with the address bar visible.

---

## Deploy it on Ubuntu with Nginx

```bash
sudo apt update
sudo apt install -y nginx git
git clone https://github.com/pravinmishraaws/Pravin-Mishra-Portfolio.git
sudo cp -r Pravin-Mishra-Portfolio/* /var/www/html/
```

Open `http://<public-ip>` in your browser. If it does not load, check that the server's firewall or security group allows HTTP (port 80).

---

## License

Free to use for learning. Replace the personal content with your own before you publish it.
