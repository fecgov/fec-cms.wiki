
Example scenario: The content team wants to convert a page originally created using a CustomPage template to a ResourcePage while maintaining
the original page ID and slug to preserve Wagtail's existing internal links and references to the page.
 
This can be done for any page type, the example below uses the most common scenario of converting a CustomPage to a ResourcePage.

1) A content team member creates a draft page in Wagtail on production using the ResourcePage template (or whatever the new page type is). We will call this the "dummy page." 
    - **Important:** Create a published copy of the draft dummy page in Wagtail. This copy will ultimately be the final page.
    - Make sure to check the `publish checkbox` when creating the copy. 
    - Make a note of this page's ID. 
    - Don't make any edits to this copy page in Wagtail as we do not want any revision history for this page.

   The page IDs used in this example:
   - Original CustomPage ID (the ID we want to keep): 1234
   - Copy of dummy ResourcePage ID: 5678

2) Log into CloudFoudry(CF) and access PSQL on production **(TWO TERMINAL TABS)**

```

FIRST TERMINAL TAB:


    # Log into CloudFoudry:
      cf login --sso
    # Target the environment you're exporting from
      cf target [-o <org name>] -s <space name>
    # Set app GUID
      cms_app_guid=$(cf app --guid cms)

    # Establish the tunnel for the SSH session
      tunnel=$(cf curl /v2/apps/$cms_app_guid/env \
      | jq -r '[.system_env_json.VCAP_SERVICES."aws-rds"[0].credentials 
      | .host, .port] 
      | join(":")')

    # Check what PG services you are running locally and stop them
      brew services list
      brew services stop postgresql@[#]

    # Start the tunnel. Leave this window open.
      cf ssh -N -L 5432:$tunnel cms

   ```

```

SECOND TERMINAL TAB:


    # In the second terminal, set credentials and database name to connect
      cms_app_guid=$(cf app --guid cms)

      creds=$(cf curl /v2/apps/$cms_app_guid/env \
      | jq -r '[.system_env_json.VCAP_SERVICES."aws-rds"[0].credentials 
      | .username, .password] 
      | join(":")')

      dbname=$(cf curl /v2/apps/$cms_app_guid/env \
      | jq -r '.system_env_json.VCAP_SERVICES."aws-rds"[0].credentials 
      | .name')

    # Connect to the database with PSQL
      psql postgres://$creds@localhost:5432/$dbname

```

Once your connected to the database with PSQL:
- '#' indicates the commands below (but don't include the '#')
- End all commands with a semi-colon
- You can use ABORT; to get out of a sequence

3) Delete the record from the `public.home_custompage` table for the original CustomPage ID:
    ```
    => BEGIN;
    BEGIN
    => DELETE FROM public.home_custompage WHERE page_ptr_id='1234';
    DELETE 1
    => COMMIT;
    COMMIT
   ```

4) Change that page's `content_type_id` in `wagtailcore_page` table to a ResourcePage (49). You can find other content_type_ids by querying: `select * from django_content_type;`
    ```
    => BEGIN;
    BEGIN
    => update public.wagtailcore_page set content_type_id=49 where id=1234;
    UPDATE 1
    => COMMIT;
    COMMIT

   ``` 

5) Change the `page_ptr_id` of the published copy of the dummy page to the original `page_ptr_id` in the `public.home_resourcepage` table :
    ```
    => BEGIN;
    BEGIN;
    => update public.home_resourcepage set page_ptr_id=1234 where page_ptr_id=5678;
    UPDATE 1
    => COMMIT;
    COMMIT

   ```
6) Now you can view the page in a browser and test in Wagtail to make sure all the content is there and it can be edited, saved, and  published. Make sure you are testing the original ID, not the dummy or the dummy copy, for example: (https://www.fec.gov/admin/pages/1234/edit/). You may need to use an icognito window or a hard-refresh to avoid confusion of Wagtail caching. If all looks good, go on to step 7. 

7) The copy of the dummy page(5678) now remains orphaned in `wagtailcore_page` table. Before you can delete this page, you have to remove any foreign key constraints it has. Attempt the delete command below to see any errors related to foreign key constraints. Likely foreign key constraints are for `wagtailcore_pagesubscription` or `wagtailcore_revision`.

   ```
    => BEGIN;
    BEGIN;
    => DELETE FROM public.wagtailcore_page WHERE id=5678;
    DELETE 1
    => COMMIT;
    COMMIT

   ERROR:  update or delete on table "wagtailcore_page" violates foreign key constraint "wagtailcore_pagesubs_page_id_a085e7a6_fk_wagtailco" on table "wagtailcore_pagesubscription"
    DETAIL:  Key (id)=(5678) is still referenced from table "wagtailcore_pagesubscription".

   ```
8) Delete foreign key constraints. Tip: for `wagtailcore_pagesubscription` the page is referenced by  `page_id`, for wagtailcore_revision it is `object_id` 
   ```
    => BEGIN;
    BEGIN;
    => DELETE FROM public.wagtailcore_pagesubscription WHERE page_id=5678;
    DELETE 1
    => COMMIT;
    COMMIT

   ```
9) Now you can go back and repeat the delete attempt in step 7, hopefully with no errors.

   ```
    => BEGIN;
    BEGIN;
    => DELETE FROM public.wagtailcore_page WHERE id=5678;
    DELETE 1
    => COMMIT;
    COMMIT

   ```
 
10) Ask content team to verify that the new page looks correct and ask them to delete their dummy page in Wagtail.

