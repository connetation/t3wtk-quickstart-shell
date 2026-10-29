.. include:: /Includes.rst.txt

.. _installation:

=====================
Starting a new project
=====================

.. _installation-clone:

1. Clone
========

.. code-block:: bash

   git clone https://github.com/connetation/t3wtk-quickstart-shell.git my-project.com
   cd my-project.com

There's no need to manually edit :file:`.ddev/config.yaml` or
:file:`composer.json` — ``ddev setup-project`` (step 2) prompts for the
project name/subdomain and renames things for you.

.. warning::

   **Watch out for name collisions:** this repo's :file:`.ddev/config.yaml`
   ships with a fixed default project name. If you've already used this
   template before and still have that other project registered under the
   same name, DDEV will error when it tries to start/rename this checkout.
   Run ``ddev list`` to check for a clash, then ``ddev stop <old-name>``
   (or ``ddev delete <old-name>`` to remove it entirely) before continuing.

.. _installation-setup:

2. Run setup (once)
======================

.. code-block:: bash

   ddev setup-project

No need to run ``ddev start`` first — ``ddev setup-project`` starts the
project automatically if it isn't running yet.

The command prompts for:

.. list-table::
   :header-rows: 1
   :widths: 20 25 30

   * - Prompt
     - Default
     - Saved to
   * - Project name
     - Derived from DDEV name
     - ``config/sites/…/config.yaml`` websiteTitle + TYPO3 site name
   * - DDEV subdomain
     - Current ``name:`` in :file:`.ddev/config.yaml`
     - :file:`.ddev/config.yaml`, DDEV restart if changed
   * - Admin username
     - ``admin``
     - TYPO3 admin account
   * - Admin password
     - ``Admin1234!``
     - TYPO3 admin account
   * - Admin email
     - ``admin@example.com``
     - TYPO3 admin account
   * - Languages
     - ``Deutsch`` (menu from :file:`languages.conf`)
     - ``config/sites/…/config.yaml`` ``languages:`` block,
       ``LANG/availableLocales`` in :file:`config/system/settings.php`

Pick one or more languages, comma-separated (e.g. ``1,2,4``), or ``Other``
to enter a custom one (title, ISO 639-1 code, locale, flag, hreflang,
404 page title) on the spot. The **first** language picked becomes the default
(``languageId: 0``, served at ``/``); every other one gets its own
``languageId``, is served at ``/<code>/``, and falls back to the default
language for untranslated pages. Every picked language except English is
added to ``LANG/availableLocales`` and its TYPO3 language pack is
downloaded (``language:update``). The 404 page is created in the default
language (e.g. "Stranica nije pronađena" at ``/stranica-nije-pronadena``
for Hrvatski; the slug is generated from the title). Edit
:file:`.ddev/commands/host/languages.conf` to change the menu itself.

Then does the following in order:

.. list-table::
   :header-rows: 1
   :widths: 10 90

   * - Step
     - What happens
   * - 1
     - ``composer install`` — installs all dependencies including ``connetation/t3wtk-sitepackage`` (as git source) from Packagist
   * - 2
     - Creates :file:`public/fileadmin/`, :file:`var/`, :file:`translations/` directories
   * - 3
     - Copies :file:`vendor/connetation/t3wtk-sitepackage/` → :file:`packages/t3wtk-sitepackage/`, removes ``.git``
   * - 4
     - Updates :file:`composer.json`: sets ``connetation/t3wtk-sitepackage: dev-local``
   * - 5
     - ``composer update connetation/t3wtk-sitepackage`` — rewires vendor symlink to :file:`packages/t3wtk-sitepackage/`
   * - 6
     - ``typo3 setup`` — creates DB schema, admin user, root page and 404 page, then ``extension:setup`` + ``cache:flush``, sets ``LANG/availableLocales`` and downloads language packs
   * - 7
     - Builds sitepackage CSS (``npm install && npm run build``) — skipped if installed from dist archive
   * - 8
     - Removes the template's ``.git`` history and runs ``git init`` — your project starts from a clean slate

.. _installation-first-commit:

3. Create your initial commit
================================

``setup-project`` wipes the template's ``.git`` history and reinitializes
an empty repository, so nothing is committed yet. Make your first commit
for the project:

.. code-block:: bash

   git add -A
   git commit -m "Initial commit"

From this point on, :file:`packages/t3wtk-sitepackage/` is fully owned by this
project. All customisations are committed here — no connection to the
upstream ``connetation/t3wtk-sitepackage`` repository remains.

.. _installation-first-login:

4. First login
=================

Open ``https://<project-name>.ddev.site/typo3``

- Username: ``admin``
- Password: ``Admin1234!`` — **change this immediately**

On a successful run, ``setup-project`` has already created and wired up
two pages for you — there is no manual root-page setup step:

- **uid 1** — the root page, titled with the project name you entered
  during setup, marked as site root (``is_siteroot``)
- **uid 2** — the 404 page, titled in the default language ("Seite nicht
  gefunden" for Deutsch, "Page not found" for English, …, see
  :file:`languages.conf`), active but hidden from menus, wired up as the 404 page via
  :file:`config/sites/sitepackage/config.yaml`'s ``errorHandling``

Log into the TYPO3 backend and both pages are already there, ready to
fill with content.
