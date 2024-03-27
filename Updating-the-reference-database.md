## Reference update pipeline
Run the reference update pipeline https://github.com/sii-companion/reference-update, either for a given `veupathdb_domain` in `params_default.config`, or for multiple domain configs using `bin/run_all.sh`. This will create a directory containing the references in either `REFERENCE_PATH` param (or the outDir specified for `run_all.sh`)
### Tip
It's best to run this on a server with plenty of storage and resources. I have been using todata1 for this purpose, with biannual reference sets stored in `/datastore/whh2g/references/`)

## Update Ruby on Rails database on server
For given Companion server, secure copy the generated reference directories to whatever `referencedirs` path is listed in `/www/companion/annot-web/config/companion.yml`. Now navigate to `/www/companion/annot-web` and run the following

    RAILS_ENV=production bundle exec rake load_references
This will update all gene models in the database for all `referencedirs`
### Tip
If you have just updated a single reference directory and don't want to go through the full reload that is triggered by the `load_references` task, you can also call it with specific domain arguments, e.g. `load_references[Hosts="/data/references/ref_hostdb/"]`.

### Be sure to restart sidekiq whenever the reference database has been updated!
    sudo systemctl restart sidekiq