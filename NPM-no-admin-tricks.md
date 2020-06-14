### Change location global installs

If you are using computer and don't have admin permissions you may not have permissions to create sim links for global binaries for example under `/usr/local/bin`. 

In my case I tried to install vue cli `yarn global add @vue/cli` but but if failed with: `error Cannot create "/usr/local/bin/vue" due to insufficient permissions.`. If you are an admin you can change permissions of the folder but if you are not you need to tell npm to create those the sim link in different directory which you have permissions to to so. Also make sure that directory is on your PATH. 

In my case I already had directory for this kind of issues `~/dev/tools/bin` and here is how to tell npm to use that one instead.

```bash
# NOTE: /bin must be a sub-directory
npm set prefix ~/dev/tools
```

and verify it by:

```bash
npm get prefix
```