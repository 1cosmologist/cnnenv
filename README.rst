=======
cnnenv
=======

Introduction
------------

This package is a fork of cmbenv environment written and maintained by Shamik Ghosh.
It contains scripts for installing cnnenv, an environment for
working on convolutional neural networks.

Quick start
-----------

Install::

    # set target
    prefix=/prepend-path-here/cnnenv # <-- where this version will be installed
    mkdir -p ${prefix}

    tmp_build_dir=/path-to-temporary-build-directory
    git clone https://github.com/1cosmologist/cnnenv ${tmp_build_dir}
    cd ${tmp_build_dir}

    unset PYTHONPATH
    export CNNENVVERSION=$(date '+%Y%m%d')-0.0.0 # <-- name of this version
    CONF=perlmutter PKGS=default PREFIX=${prefix} ./install.sh |& tee install.log

Load the environment installed above::

    module use ${prefix}/${CNNENVVERSION}/modulefiles
    module load cnnenv



Bash convenience functions::
    
    cnnprefix=$SCRATCH/cnnenv
    installcnnenv () {

        tag=0.0.1
        branch=master
        if [ ! -z $1 ] ; then    tag=$1; fi
        if [ ! -z $2 ] ; then branch=$2; fi

        export PYTHONPATH=
        cd
        export CNNENVVERSION=$branch-$tag
        rm -rf $cnnprefix/$CNNENVVERSION
        tmp_build_dir=$SCRATCH/cnnenv
        rm -rf ${tmp_build_dir}
        git clone -b $branch https://github.com/1cosmologist/cnnenv ${tmp_build_dir}
        cd ${tmp_build_dir}
        # echo $PATH
        echo `which python3`
        CONF=perlmutter PKGS=default PREFIX=${cnnprefix} ./install.sh |& tee install-${CNNENVVERSION}.log
    }

    loadcnnenv () {
        
        tag=0.0.1
        branch=master
        if [ ! -z $1 ] ; then    tag=$1; fi
        if [ ! -z $2 ] ; then branch=$2; fi

        export CNNENVVERSION=$branch-$tag
        module use ${cnnprefix}/${CNNENVVERSION}/modulefiles
        module load cnnenv
        source ${cnnprefix}/${CNNENVVERSION}/conda/bin/activate
    }

On MacOS::
    
    cnnprefix=/Users/shamik/opt/cnnenv
    installcnnenv () {

        tag=0.0.1
        branch=mac
        if [ ! -z $1 ] ; then    tag=$1; fi
        if [ ! -z $2 ] ; then branch=$2; fi

        export PYTHONPATH=
        cd
        export CNNENVVERSION=$branch-$tag
        rm -rf $cnnprefix/$CNNENVVERSION
        tmp_build_dir=/Users/shamik/opt/cnnenv
        rm -rf ${tmp_build_dir}
        git clone -b $branch https://github.com/1cosmologist/cnnenv ${tmp_build_dir}
        cd ${tmp_build_dir}
        chmod a+x ./mac-install.sh
        # echo $PATH
        echo `which python3`
        CONF=mac PKGS=mac-default PREFIX=${cnnprefix} ./mac-install.sh |& tee install-${CNNENVVERSION}.log
    }

    loadcnnenv () {
        
        tag=0.0.1
        branch=mac
        if [ ! -z $1 ] ; then    tag=$1; fi
        if [ ! -z $2 ] ; then branch=$2; fi

        export CNNENVVERSION=$branch-$tag
        source ${cnnprefix}/${CNNENVVERSION}/conda/bin/activate
    }