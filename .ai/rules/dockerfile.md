---
paths:
  - Dockerfile
---

# Dockerfile

## PHP 8.6 images need mbstring installed explicitly
The dunglas/frankenphp php8.6 images ship without mbstring (php8.3–8.5 included it). symfony/polyfill-mbstring does not define mb_strimwidth(), which Str::limit() and Termwind call, so the code fails at runtime with "Call to undefined function". Keep `install-php-extensions mbstring` in both the assets and runtime stages. Lando 3.26 tops out at php:8.5, so .lando.yml runs 8.5 while the image and CI run 8.6.
