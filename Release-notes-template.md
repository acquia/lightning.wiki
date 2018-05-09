```html
<h3>Install</h3>
<p>For the best developer experience and dependency management, DO NOT use the packaged links above. Install with composer using the following command: <code>composer create-project acquia/lightning-project MYPROJECT</code> Or click the "Install with Composer" button below:</p>
<div class="node-type-project-release">
    <div class="preface">
        <div class="views-row-1"><a class="download" href="https://github.com/acquia/lightning-project/blob/master/README.md#get-started">Install with Composer</a></div>
    </div>
</div>

<h3>Changelog</h3>
<ul>
    <li>Drupal core has been security update to 8.4.7 (SA-2018-003)</li>
    <li>Lightning Core has been update to 2.3.0 which fixes an incompatibility with Search API 1.8.0.</li>
</ul>

<h3>Update Steps</h3>

<ol>
    <li>
        <p>Update your codebase:</p>
        <pre><code>
            composer self-update
            composer require acquia/lightning:~3.1.2 --no-update
            composer update
        </code></pre>
    </li>
    <li>
        <p>Run database updates (if required - depending on the version from which you are updating):</p>
        <pre><code>
            drush cache:rebuild
            drush updatedb
        </code></pre>
    </li>
    <li>
        <p>Run Lightning configuration updates (if required - depending on the version from which you are updating):</p>
        <pre><code>
            drush cache:rebuild
            drush update:lightning
        </code></pre>
    </li>
</ol>

<p>For general update instructions see <a href="https://github.com/acquia/lightning/blob/8.x-3.x/UPDATE.md">UPDATE.md</a>.</p>
```