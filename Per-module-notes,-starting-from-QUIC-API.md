Towards lowering miTLS for Quic

## Main API

In the dev branch, see src/tls/README.md for a broad description of various source files

It states that the handshake API is in TLS.Handshake.

However:

* It is based on epochs, and there have been lots of discussion regarding redesigning it

  I also don't understand exactly how that interface is intended to be used directly.

  There's this wiki page, it has a lots of detail along many
  dimensions, but I don't have a clear picture from it of what we're
  supposed to be aiming for:

https://github.com/mitls/mitls-papers/wiki/Low*-API-design-for-TLS-and-QUIC

And this issue:

https://github.com/mitls/mitls-papers/issues/62

### mitlsffi and the Quic.fst API

* The current interface consumed by msquic is defined in
  libs/ffi/mitlsffi.h and implemented in src/tls/cstubs/mitlsffi.c

  The interface has two parts. The first part is for the TLS
  socket-like API and is irrelevant for msquic.

  The main API for quic begins "* QUIC API".

  This F* side of this API is implemented in src/tls/QUIC.fst
  This API is wrapped in cstubs/mitlsffi.c for use from msquic

  Its main usage style seems to be simple enough:

  1. Create a handshake instance:
     int MITLS_CALLCONV FFI_mitls_quic_create(quic_state **state, const quic_config *cfg)

  2. Run the handshake by repeatedly calling:

     int MITLS_CALLCONV FFI_mitls_quic_process(quic_state *st, quic_process_ctx *ctx)

     Which calls Quic.fst process_hs:

     - With an hs_in, which are input bytes received on the record as
       input to the handshake and the maximum bytes that can be
       returned

     - Responds with an hs_out which contains
       - bytes that this handshake instance needs to send,
       - how many bytes of the input were consumed
       etc.

  3. Extract record-layer raw keys to use in Quic:
     int MITLS_CALLCONV FFI_mitls_quic_get_record_key(quic_state *st, quic_raw_key *key, int32_t epoch, quic_direction rw)

  4. Free: void MITLS_CALLCONV FFI_mitls_quic_free(quic_state *state)

  Part of its complexity comes from relating data structures used by Quic to what is used by miTLS.
  E.g., translating a quic_config to a TLSConstants_config

  I don't yet know how some of the auxiliary functions are meant to be run, e.g.,

  extern int MITLS_CALLCONV FFI_mitls_get_hello_summary(const unsigned char *buffer, size_t buffer_len, int has_record, mitls_hello_summary *summary

### TLS.Handshake

Provides the main epoch-oriented API.

1. `create` a handshake instance in a specific role, providing a TLSConstants.config

   What is our plan for configs? See https://github.com/project-everest/mitls-fstar/issues/235
   and the second on configs below

2. to_be_written: which indicates if there are bytes to be sent. Sending takes priority

3. next_fragment_bounded: which returns a fragment of bytes to be sent

4. recv_fragment: Which accepts bytes from the other side to be consumed by this instance

5. get_key which extracts the key associated with an epoch

This module implements the TLS Handshake state machine. See for example recv_fragment, that advances the state machine based on the current state and parsing the received bytes as per the expected flight.

The module uses TLS.Handshake.Client and TLS.Handshake.Server for client/server specific functionality at each state.

The result of each (or only some?) step of the state machine is returned via the `TLS.Handshake.Receive.incoming` type.

### TLS.Handshake.Client and TLS.Handshake.Server

Implement the TLS Handshake state specific functionality. The modules have interfaces, so quite easy to see the functionality they implement. The interfaces are quite small, half if we only consider 1.3.

Implementing state specific functionality involves advancing transcripts, sending messages to the other side (via TLS.Handshake.Send that seems to be doing the serialization)

### TLS.Handshake.Machine

Provides common functionality (types, helper functions) to TLS.Handshake.Server and TLS.Handshake.Client. For example, the type state is defined here.

### TLS.Handshake.Send

### TLS.Handshake.Receive

### TLS.Handshake.ParseFlights

    Using EverParse to parse flights of incoming messages

### TLS.Handshake.Transcript

### Negotiation

### Negotiation.Version: Version negotiation, with sample low-level code

### Negotiation.Writers: An experiment with low-level writers for extensions (should move to experiments)?

### Configurations: TLS.Config

    See https://github.com/project-everest/mitls-fstar/issues/235