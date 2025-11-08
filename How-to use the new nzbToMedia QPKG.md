![Static Badge](https://img.shields.io/badge/page_status-live-green?style=for-the-badge)

The nzbToMedia QPKG has been updated and works a little differently. It should be more reliable and flexible than before. Your post-processing scripts no-longer need to be in the 'Download' or 'Public' shares. 

When nzbToMedia is installed, be sure to set your SABnzbd (or nzbget) 'Scripts Folder' to the path nzbToMedia scripts are stored-in: `nzbToMedia/repo-cache`.

Example: if nzbToMedia is installed in `/share/CACHEDEV1_DATA/.qpkg/nzbToMedia`, your SABnzbd (or nzbget) 'Scripts Folder' must be set to `/share/CACHEDEV1_DATA/.qpkg/nzbToMedia/repo-cache`.

The scripts path is selectable through the SABnzbd (or nzbget) web UI.

`autoProcessMedia.cfg` is now kept in `nzbToMedia/config`.

For existing nzbToMedia users, your current `autoProcessMedia.cfg` will be automatically transferred into `nzbToMedia/config`, and a symlink created from `nzbToMedia/config/autoProcessMedia.cfg` into `nzbToMedia/repo-cache`. 

> [!IMPORTANT]
> **Only** edit the original `autoProcessMedia.cfg` file in the `nzbToMedia/config` path.
