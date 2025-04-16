# Rationale

In current practice, when a researcher orders DNA containing sequences
of concern, or a potentially pathogenic cell culture, the provivder
servicing the order must typically reach out to the customer for
additional information to properly authorize the transaction. This
process seeks to answer critical questions such as whether the customer
has a legitimate research need for the organism and can safely handle
it. Every time the customer makes a similar order, the provider must
either consult prior records (without knowing if its information might
have gotten stale) or repeat its work in verifying the customer. In
addition, customers who order from multiple providers must redundantly
provide the same information and justifications to each provider. This
is expensive in time and effort for both customers and providers, and is
also completely impractical for systems such as benchtop DNA
synthesizers, where having to interact with a human for authorization
for every single order moots the speed advantages of benchtop synthesis
in the first place.

The SecureDNA *exemption certification system* (*exemption system* or
*ES* for short) is designed to streamline and simplify this process, by
putting all the work of vetting a particular customer's access to
particular SoCs or organisms *up front*, in a manner which can be done
*once* and then *reused* across all providers, and in a way which
*enables instant machine verification*, hence allowing benchtop
synthesizers to be safely used for creating such sequences, but without
allowing unauthorized users the same capability.

Note that the majority of customers order only benign sequences or
organisms, hence most customers never need to know anything about the
exemption system, because they will never use it. The exemption system
is only useful or necessary for customers who order regulated or
hazardous organisms or components.

Like the rest of SecureDNA's customer-facing infrastructure, the
exemption system is open source and free to use.

# What can the exemption system authorize?

The exemption system allows a customer to be individually authorized to
order any combination of:

-   An entire named organism (`Bluetongue virus`), which will exempt the
    full sequence of that organism
-   A particular set of sequences described by Genbank accession numbers
    (`NC_006023.1`), which will exempt the entire sequence of that set
    of ANs
-   A particular set of sequences in a FASTA file, such as part of an
    oligo pool, which will exempt all sequences mentioned in that file

This allows fine-grained control if desired, e.g,. a customer may order
only a particular gene of an organism, but not all pathogenic genes, or
a customer may order a handful of oligos which are a part of some
hazardous organism, without necessarily granting permission to order the
whole thing. On the flip side, a customer whose lab works with entire
organisms, and whose BSA knows they can be trusted to do so safely, can
easily obtain blanket authority to order any pieces of it they wish.

# Who are the parties involved?

The exemption system is primarily designed to be used by:

-   Principal investigators ("PIs") and other researchers ("customers")
    who order DNA sequences or cell cultures, and/or their graduate
    students and technicians
-   Biological safety authorities ("BSAs")
-   Centralized DNA providers and cell culture collections
-   Benchtop DNA synthesizers

In general, the assumption is that a PI or their lab members will be
*customers* of a centralized provider, or *users* of a
benchtop-synthesis system, while a BSA is the *administrator* entrusted
to determine whether the lab is capable of safely handling the
biological products involved and has a legitimate research interest in
obtaining them.

In current practice, a BSA will typically evaluate a research proposal
(in hardcopy or as a PDF), possibly as part of a committee, and will
then sign off on it or otherwise create some document indicating their
concurrence with the proposal. Their correspondence serves as potential
authorization if a provider asks a customer for additional documentation
about an order.

The exemption system uses this existing structure, but replaces the
BSA's free-form correspondence about a research agenda with a precise,
machine-readable representation which can be evaluated by computers
directly, without involving humans in further decisonmaking. The
BSA must do this work *only once* for any given researcher and
collection of organisms. Their authorization may then be presented to
any number of providers or benchtops without further involving the BSA.

# Authorizing an order

An *exemption token* specifies that a particular customer has been
authorized by a particular BSA to order a particular set of SoCs or
organisms. Once granted, it may be used with any participating
provider or benchtop.

Exemption tokens have a lifecycle. The simplest scenario is:

-   A customer *requests* the issuance of a token from a BSA; this
    request includes precise descriptions of particular SoCs or
    organisms.
-   The BSA evaluates the customer's request in light of their research
    agenda and lab capabilities.
-   If approved, the BSA returns a *token* to the customer, which the
    customer saves.
-   Whenever the customer submits an order to an provider, or asks a
    benchtop synthesizer to produce a sequence, they also include the
	BSA-provided token along with the order.
-   The provider or benchtop verifies both the authenticity of the
    token, and whether the token is relevant to the submitted order.
	This verification is computational and requires no human input;
	the result determines whether or not to proceed with synthesis.

This is not the only possible scenario. For example, the principal
investigator of a lab can obtain a type of token from a BSA which
allows them to authorize their own lab members to make a *subset* of
what the PI is authorized to make, hence transforming the PI into a
sort of limited-authority BSA. When used in this way, a PI will
request a token with a fairly long lifetime (likely between one and
three years) which authorizes all organisms in the lab they they
foresee making in the near future. The PI may then individually
authorize various lab members for some or all of these organisms,
handing each one a token with a much shorter lifetime (a few months)
which each lab members can use to make orders of providers to support
their work. This minimizes the paperwork between the PI and the BSA,
and also means that a BSA need not know about the comings and goings of
individual students in a shared lab space, or which member is actually
working on what.  The BSA merely needs to authorize the lab itself,
yet every order is placed by a *specific* person, without shared
credentials or other poor security practices.

# Hierarchical delegation of authority

A BSA's authority to issue tokens itself stems from a permission granted
to the BSA. This permission is delegated from some other body, such as
the BSA's university or company; in turn, the university or corporate
entity is itself authorized by, for example, some regional authority
such as a governmental biosecurity or funding agency.

Delegating authority in this way has a number of advantages:

First and foremost, it means that when someone is deciding whether to
grant a permission, they are likely to *personally know* who they are
authorizing. Specifically, a BSA in a university almost certainly knows
each faculty member or research group which is applying for an
exemption. This simplifies otherwise insecure and inconvenient methods
of *identifying the person making the request*: A BSA can always call
someone up on the phone, or visit their office, if they have any doubt
that a request is authentic, or if they need additional details to
decide whether to grant a token or to ask for changes instead.
Similarly, a granting institution knows which institutions are grantees,
and who their official contacts are.

Second, it insulates levels closer to the regional or institutional
level from the constant churn of which researchers are where and who
their students are, and avoids constant updating of paperwork in central
offices.

Third, delegation in this fashion is robust; there is no single database
which might be unavailable or compromised. This means that no single
failure can prevent the system from working, and there is no central
database which might be breached or stolen, revealing who is ordering
what sorts of organisms. This feature of distributed delegation is why
the certificates used to authenticate websites on the Internet work
similarly.

# Authenticity of tokens

A token which authorizes an order is ultimately authenticated by
checking cryptographic signatures at every level---all the way back from
that token, through the BSA, through the body which authorized that BSA,
and ultimately to the root of the chain. This series of checks thus
forms a chain of authority. At every point in the chain, a parent can
only create a child if a private key, known to the owner of the parent,
is used as part of the creation of the child. This guarantees that each
signer was authorized to sign, and signed the precise token being
presented.

Signing a token, or using one for an order, mandates use of some sort of
two-factor authentication, such as a hardware Yubikey, or a software
TOTP authenticator app on a smartphone. This means that even the theft
of a token, its private key, and the passphrase used with that private
key does not allow use of the token unless its owner's 2FA has also been
somehow stolen.

Tokens expire. Typically, a token belonging to a principal
investigator might expire three years from issuance, while those
belonging to their graduate student might expire in three months. BSA
tokens might expire yearly. Tokens can be renewed, but reasonable
expiration periods help to keep old tokens from being valid after
their owners might have switched jobs. The software which grants
tokens can also be used to renew them---a token near its expiry date
can be presented anew to its signer, and the signer can simply issue a
new one with an updated expiration if they still believe its use to be
valid.

In addition, tokens also specify the set of shipping addresses to which
the order may be sent. Thus, even if a token is stolen or misused, a
provider who respects the shipping information in the token will not
ship to a different address than that associated with the token.

# Political considerations

Currently, SecureDNA itself controls the root token for the exemption
hierarchy in order to boostrap adoption. However, it is expected that
at some point additional roots may be created which are owned by, for
example, screening consortia, or national governments; these entities
will then authorize their own regional or institutional entities, who
themselves determine which BSAs will be able to issue tokens.

# Privacy

SecureDNA's screening servers never know which sequences are being
screened by the customer; the on-premises SecureDNA client uses
cryptographic techniques such that these sequences are never transmitted
to the servers in a way which allows recovering the originals.

Note that, when SecureDNA receives any order (with or without an
associated exemption token), SecureDNA does not know who the
*customer* is, but only who their *provider* is---the client software,
run at the provider's premises, does not know who the customer is and
thus cannot transmit this information to the servers. (For benchtops,
SecureDNA knows the machine serial number, its vendor, and---if the
customer is not using a VPN---their IP address.)

However, exemption tokens must, by definition, mention which organism(s)
or sequences are authorized. This can leak information either to the
customer's provider, or to SecureDNA. Customers who wish to hide some of
this information from either their provider or SecureDNA have several
ways to do so; each of these adds some complexity to the process and
most are not relevant to any individual customer, so they are not the
default. We discuss these scenarios in the following sections.

## The provider

A token which authorizes a large number of sequences, used with an order
which only mentions a few of them, leaks information to the provider
about which other sequences potentially *might* be ordered by the
customer in the future.

Customers who mistrust their providers can specify, when requesting a
token from a BSA, that it be *subsettable.* Subsetting a token allows
the BSA to authorize subsets of the original request, in a way which
allows customers to supply individual subsets without having to go back
to the BSA to get a different token. Thus, a customer can ask for a
large set of permissions, but only supply the *relevant* permissions to
each provider for each individual order.

## SecureDNA

A customer presenting a token to the screening system along with their
order is necessarily leaking some information to SecureDNA. By default,
exemption tokens identify the customer themselves, because the customer
has signed them. However, if the BSA agrees (and if the entire chain
which authorizes the BSA *also* agrees that this BSA should have this
ability), the customer may request that the token issued by the BSA is
*blinded.* This blinding omits information about *who this token belongs
to,* hence meaning that this information is not leaked to SecureDNA's
servers.

Note, however, that the issuing BSA *is* identified. Providers
therefore have the ability to ask the BSA who the actual customer
was. This might happen if, for example, a customer submits a blinded
exemption and a requested sequence the provider finds alarming enough
that it notifies law enforcement. Thus, blinded exemptions protect the
customer's privacy *against SecureDNA,* but not against their provider
or their BSA.

# Technical details

The exemption system is primarily a traditional public-key
infrastructure (PKI) system, using a non-TLS form of
certificates. Unlike TLS certificates, it does not authenticate domain
names at all and is not tied to the domain name system. Tokens are
typically leaf certificates with some extra fields; all other portions
of the system, back to the root, are certificates with the same set of
valid fields. This system is also used to identify individual benchtop
synthesizers, and SecureDNA's own servers, but each of those are an
entirely separate chain of certificates, and the three chains have
three separate roots.

The entire system is available as open source from the [SecureDNA github
repository](https://github.com/SecureDNA).
