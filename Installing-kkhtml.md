A number of tools need to be installed.

The ``kkhtml`` program is implemented in Python, a compatible Python needs to be installed
on your machine and the Python source code needs to be downloaded to your machine. I would prefer us to use
"bitbucket/git" for this.

Required:

<dl>
    <dt>Git</dt>
    <dd>Git is used to download the software to your machine, so that when a new version is available, 
    you can easily download it. Not realy required, but you need to have some procedure to have access 
    to the sqltranspy source tree. </dd>

<dt>GitHub</dt>
    <dd>The repository has been migrated from bitbucket to github. The source code is private repository, in https://github.com/lourensm/sqltranspy. I use the ssh/git access to the repository. It does require some setting up:
  For windows, I would suggest to open a cmd window. Look at the directory \Users\You\.ssh\id_rsa.pub. If that file is missing, try calling
  $ ssh-keygen 
  If now you have \Users\You\.ssh\id_rsa.pub, go to your GitHub web site and find the place where you can add an ssh-key.

</dd>

<dt>Python</dt>
    <dd>The software runs on Python. You need a working Python plus (probably) some additional packages.
    LATEST: the supported version is currently the py3 branch, which requires python 3.

    What I suggested was to have Anaconda2 installed and add python3 if not present:

    In the Anaconda window:

    * conda create -n py3 python=3

    Only once:

    * >/ cd sqltranspy

      >/ pip install -r requirements.txt

   Probably if you install Anaconda3, python3 is already available as standard.
</dd>
</dl>