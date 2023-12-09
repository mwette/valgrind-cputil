
include $(top_srcdir)/Makefile.tool-tests.am

SUBDIRS = .
DIST_SUBDIRS = .

check_PROGRAMS = demo1 demo2

AM_CFLAGS   += -I..
# consider -mno-sse -mno-mmx

demo1_LDADD = -lm
demo2_LDADD = -lm

