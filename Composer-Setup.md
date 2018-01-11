Modify comopser.json

Add
`
        {
            "type": "vcs",
            "url": "https://github.com/avatarnewyork/composer-patches"
        },
`

to the "repositories" list.

Run the command `composer require cweagans/composer-patches:"dev-patch-report-check"`  
This will get the patched version from the avatarnewyork repo.  

To confirm open up Patches.php and check line 123, you should see two offset lines which are the modified lines.