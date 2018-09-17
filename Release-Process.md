## Tagging MVP Releases

Each MVP release is tagged before its deployed:

    git tag -a 0.x.0 -m "Tagging MVP x release"
    git push --tags
    bundle exec cap qa deploy

## Resetting QA

Prior to each demo or retrospective, its good to have a clean system with no leftover objects. Log into QA and reset the system:

    RAILS_ENV=production bundle exec rake cho:benchmark:reset
    touch tmp/restart.txt

## Run Benchmarks

After each MVP release, run benchmark tests to capture any changes in performance. Log into QA, and from the application directory:

    RAILS_ENV=production bundle exec rake cho:benchmark:reset
    RAILS_ENV=production time bundle exec rake cho:benchmark:collections[100000]
    RAILS_ENV=production bundle exec rake cho:benchmark:reset
    RAILS_ENV=production time bundle exec rake cho:benchmark:works[100]

This will take several hours. When it's finished, copy the csv output files from the tmp directory to your home directory to later analysis.
    

    

